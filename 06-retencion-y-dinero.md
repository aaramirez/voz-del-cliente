---
titulo: "De la nota a la retención: churn, valor del cliente y qué sí se puede afirmar"
curso: "La voz del cliente y del usuario"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De la nota a la retención: churn, valor del cliente y qué sí se puede afirmar

*A fines de noviembre de 2026, Valeria Saavedra le pregunta a Paula Méndez de dónde sale el beneficio de 500.000 dólares que el plan le atribuye al programa de retención, y cuántos dólares valdría subir un punto de satisfacción. Paula sabe que prometer una cifra sería un error. Este capítulo enseña a medir quedarse o irse (retención y churn), a calcular cuánto vale un cliente en el tiempo, a separar lo que se dice de lo que se hace, a no confundir correlación con causalidad, a mirar cuándo se pierden los clientes con cohortes y a pasar de una mejora a un efecto en dinero, con su rango. Harás dos laboratorios y una práctica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html.

A fines de noviembre de 2026, **Valeria Saavedra**, la directora financiera de **Alimentos Ejemplo**, detiene a **Paula Méndez** en el pasillo del comité. En el plan hay dos iniciativas con las que ella tendrá que cuadrar el presupuesto: las **rutas urbanas de logística** (costo de 40.000 dólares, beneficio estimado de 360.000 al año) y el **programa de retención** (costo de 100.000, beneficio estimado de 500.000 al año). «Paula, tu programa de voz del cliente dice que la satisfacción importa. Bien. Si subimos la nota un punto, ¿cuántos dólares son? Dime un número».

Paula no se lo dice. No porque no quiera, sino porque no existe: entre una nota y un dólar hay cinco eslabones, y la mayoría no se ha medido. Lo que sí puede entregarle es un **rango**, con sus supuestos y la manera de comprobarlo. Este capítulo recorre esos eslabones. Una aclaración: el cálculo a fondo del churn y del valor del cliente es de «Árboles de valor»; aquí solo se usa para conectarlo con lo que la gente dice. Todas las cifras son **sintéticas**.

## Quedarse o irse: retención y churn (*churn*, tasa de bajas) de las cadenas y de los consumidores

Una bañera con el desagüe abierto: el grifo es lo que se vende a clientes nuevos, el desagüe es el cliente que se va. Puedes abrir más el grifo, pero si el desagüe es grande, el nivel no sube. Mirar solo las ventas es mirar el grifo; la **retención** mira el desagüe.

> **Imagínalo así.** La bañera con el desagüe abierto. La **retención** (*retention*) es la parte de los clientes de hoy que sigue comprando al cabo de un periodo. El **churn** (*churn*, o tasa de bajas) es lo contrario: la parte que se fue. Si el churn mensual es 2,0 %, la retención mensual es 98,0 %.

En Alimentos Ejemplo, el churn mensual de noviembre de 2026 es **2,0 %** sobre **200.000 clientes activos**: unos 4.000 clientes al mes. Parece poco, pero se acumula: la retención de 12 meses no es 76 % sino algo más alta (78,5 %), porque cada mes se pierde el 2 % de los que quedan, que son cada vez menos. La cuenta es 1 − 0,98¹² ≈ **21,5 %** de churn anual, unos 43.000 clientes al año. Ese churn mensual se reparte por motivo declarado (la cuenta completa está en [«Árboles de valor», capítulo 13](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html)):

| Motivo | Puntos porcentuales al mes | Clientes al mes (de 200.000) |
|---|---|---|
| Entregas fallidas o incompletas | 0,5 | 1.000 |
| Falta de pago o de crédito | 0,4 | 800 |
| Precio o competencia | 0,4 | 800 |
| Calidad | 0,3 | 600 |
| Mala atención | 0,3 | 600 |
| Cierre o mudanza | 0,1 | 200 |
| **Total** | **2,0** | **4.000** |

*Diagrama: **La bañera de Alimentos Ejemplo.** Un recipiente con 200.000 clientes activos. Del grifo entran los clientes nuevos; por el desagüe salen cada mes 4.000, el 2,0 %. A la derecha, seis barras horizontales con los motivos declarados de la baja: entregas fallidas 0,5 puntos, falta de pago 0,4, precio o competencia 0,4, calidad 0,3, mala atención 0,3 y cierre o mudanza 0,1. Debajo, la cuenta anual: 1 − 0,98 elevado a 12 es 21,5 %, unos 43.000 clientes al año.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-diagrama-1))

Dos precisiones importantes para cualquier área:

**Qué es una baja.** Los clientes de Alimentos Ejemplo (cadenas, distribuidores, tiendas, compradores en línea) no cancelan un contrato: simplemente **dejan de comprar**. Entonces, «baja» depende de una regla: por ejemplo, ningún pedido en 90 días (la regla de «en riesgo» del [capítulo 9 de «Analítica de datos»](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html)). Cambiar la regla de 90 a 60 días cambia el churn sin que un solo cliente haya hecho algo distinto. Por eso la definición se escribe y no se cambia a mitad de año.

**Churn de cuentas y churn de ingresos.** Cuando las cuatro cadenas grandes del sur compraron un 77,6 % menos entre septiembre y noviembre de 2026 contra el mismo periodo de 2025 (como cuenta «Analítica de datos para el negocio»), **no se fue ninguna**: siguen comprando, pero mucho menos. El churn de cuentas (*logo churn*) no se movió; el **churn de ingresos** (*revenue churn*) sí, y fuerte. Una voz del cliente que solo mire quién se va llega tarde: la señal está en quien compra menos. Esa caída era, justamente, lo que la voz del cliente debió anticipar.

Y una limitación del lado del **consumidor**: Alimentos Ejemplo no sabe quién es el consumidor que compra las galletas en un supermercado. Solo ve su retención en la tienda en línea (donde cliente y usuario suelen ser la misma persona) o en programas de lealtad. En los otros canales, la «retención» del consumidor se ve indirectamente: la cadena que reduce el espacio en la góndola es la que detecta que la gente ya no lo lleva.

## El valor del cliente en el tiempo (*Customer Lifetime Value*, CLV): lo que una tienda vale durante todos los años que compra

Un inquilino que paga el arriendo durante diez años vale mucho más que uno que se va a los seis meses, aunque el arriendo mensual sea el mismo. El **valor del cliente en el tiempo** (*Customer Lifetime Value*, CLV) es el equivalente: lo que un cliente deja a la empresa mientras sigue comprando. Para calcularlo bien, **se usa el margen, no el ingreso**: lo que queda después de los costos variables.

En el ejemplo: un cliente promedio compra 10 cajas al año. Cada caja cuesta 25,50 dólares en costos variables y se vende a 50, así que deja 24,50 dólares de **margen de contribución** (*contribution margin*: lo que queda de cada caja después de los costos variables). Por cliente son **245 dólares al año**. La versión más simple del CLV es esa cifra multiplicada por la cantidad de años que se espera que el cliente se quede:

- Años esperados ≈ 1 ÷ churn anual = 1 ÷ 0,215 ≈ 4,65 años.
- **Sin descontar**: 245 ÷ 0,215 ≈ **US$1.140**.

Pero un dólar que llega dentro de cuatro años vale menos que un dólar de hoy: se puede invertir, se pierde por inflación, se corre riesgo. Se **descuenta** con una **tasa de descuento** (*discount rate*): la de Alimentos Ejemplo es 12 % (su costo de capital, el *WACC*, *Weighted Average Cost of Capital*, costo promedio ponderado de capital). La aproximación simple suma la tasa al churn en el denominador:

**CLV ≈ margen anual ÷ (churn anual + tasa de descuento) = 245 ÷ (0,215 + 0,12) ≈ US$731.**

Ese es el valor de un cliente **hoy**. Dos aclaraciones: «Árboles de valor» calcula el CLV con el churn **mensual** sin descontar y obtiene unos US$1.021; la diferencia con los US$1.140 de aquí es de convención (mes contra año): US$1.021 equivale a tratar el churn como 24 % anual (12 × 2 %, 245 ÷ 0,24) frente al 21,5 % compuesto de aquí. La diferencia de ambos con US$731 es el descuento. En este curso se usa US$731, que es la cifra prudente para un argumento ante finanzas.

*Diagrama: **De 245 dólares al año al valor del cliente.** A la izquierda, una barra pequeña: el margen de un cliente en un año, US$245. A la derecha, dos barras largas: el CLV sin descontar, US$1.140 (245 dividido entre 0,215 de churn anual), y el CLV descontado al 12 %, US$731 (245 dividido entre 0,215 más 0,12). Una flecha indica «más churn, menos años». Debajo, la comparación: si el churn mensual bajara de 2,0 % a 1,5 %, el churn anual sería 16,6 % y el CLV descontado subiría a US$857.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-diagrama-2))

Esa última cifra es la utilidad práctica del CLV: **da el precio de una mejora**. Si arreglar las entregas bajara el churn mensual de 2,0 % a 1,5 % (sacando los 0,5 puntos de las entregas fallidas), el churn anual bajaría a 16,6 %, y el CLV de cada cliente subiría de US$731 a unos US$857, 126 dólares más por cliente. Con esa cuenta, por ejemplo, se decide cuánto vale gastar para retener a un cliente: nunca más que lo que vale su mejora.

El CLV es una **aproximación**. Supone churn constante, margen constante y un cliente «promedio». Una cadena grande y una tienda de barrio no valen lo mismo: el CLV se calcula por segmento (los de «Analítica de datos», capítulo 9) y no con un solo promedio. La explicación completa y el árbol de valor están en [«Árboles de valor»](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html); aquí solo importa para pasar de una mejora a dólares.

## Lo que se dice y lo que se hace: la intención declarada contra la baja real

Cuando alguien promete «el lunes me inscribo en el gimnasio», la promesa es sincera. Pero el lunes llueve, el gimnasio queda lejos y el dinero se acaba. La **intención declarada** (lo que se dice en una encuesta: «sí, volvería a comprar») no es la **conducta** (lo que se hace). Se parecen, pero no son lo mismo.

Hay tres razones por las que se separan:

1. **La respuesta es en abstracto y la decisión es concreta.** Se contesta «¿recomendaría?» sin el precio, sin la góndola vacía ni la oferta de la competencia al lado.
2. **La encuesta solo llega a quienes siguen.** Quien ya se fue no está en la lista para la próxima ronda. Una encuesta con un índice de recomendación neta alto (NPS, *Net Promoter Score*, el del capítulo anterior) puede describir a los sobrevivientes, no a quienes se perdieron.
3. **El motivo declarado no siempre es el real.** El comprador que dice «me fui por precio» puede estar diciendo lo más cómodo; si el registro de bajas guarda un motivo por cliente, suele escribirlo una persona del equipo con la información que tiene, no el cliente.

Para comprobar cuánto se parecen lo dicho y lo hecho hay un camino: **unir las dos tablas**. En la encuesta de las cuentas comerciales cada respuesta tiene una cuenta con nombre, y esa cuenta tiene un historial de compras. Se toma el NPS de cada una y se mira qué pasó con sus compras en los 12 meses siguientes. Es lo que hace el siguiente laboratorio con 40 cadenas de ejemplo. Con las encuestas anónimas de consumidores no se puede: sin un identificador no hay forma de saber qué hizo quien respondió. En el [capítulo 14](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html) se ve qué se necesita para unirlas con consentimiento.

## Correlación no es causalidad: clientes satisfechos que igual se van, y clientes molestos que se quedan por falta de opción

Donde hay más ambulancias hay más muertos, pero la ambulancia no mata a nadie: llega porque hay emergencias. Dos cosas que suben juntas (**correlación**) pueden deberse a que una causa a la otra, a que una tercera mueve a las dos o a la casualidad. Esto lo desarrolla [«Analítica de datos para el negocio», capítulo 7](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html). Aquí importa porque, con la nota y la baja, hay cuatro casos:

*Diagrama: **Nota y baja: cuatro cuadrantes.** Una rejilla de dos por dos. El eje horizontal es la nota (baja a la izquierda, alta a la derecha) y el vertical es lo que pasó (se queda arriba, se va abajo). Arriba a la derecha: contentos que se quedan, el caso esperado. Abajo a la izquierda: descontentos que se van, el otro caso esperado. Arriba a la izquierda: descontentos que se quedan, por falta de opción, contrato o costo de cambiar; son «cautivos» y no son leales. Abajo a la derecha: contentos que se van, por precio, cierre o mudanza, o porque un competidor llegó. Los dos cuadrantes inesperados, arriba a la izquierda y abajo a la derecha (en rojo), son los que una correlación simple esconde.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-diagrama-3))

El cuadrante del descontento que se queda es el más peligroso para la empresa, porque parece sano. Una cadena que está molesta pero tiene un contrato o no encuentra otro proveedor con el mismo producto no se va **ahora**, pero se irá cuando aparezca la alternativa, o comprará menos de lo que podría. Una cadena **cautiva** no siempre tiene nota baja: su nota no predice lo que hará. Puede tener un NPS bajo y una baja nula, o un NPS alto y quedarse igual, y eso debilita la relación entre ambos números.

El laboratorio de abajo usa un conjunto **inventado** de 40 cadenas: para cada una, su NPS y la caída de sus compras el año siguiente (en porcentaje; un valor negativo es que compró más). Diez de ellas son cautivas, por contrato o por falta de proveedor alternativo. Con las 40 juntas, la nota **explica solo un 14 %** de las caídas (el coeficiente de determinación, *coefficient of determination*, r², es 0,14). Quitando las 10 cautivas, el r² sube a **0,51**: más de la mitad de la variación de la baja se asocia con la nota, y aun así queda casi la otra mitad sin explicar. Entre las cautivas, el r² es 0,01: ahí la nota no dice nada de lo que harán.

> **Laboratorio interactivo: Nota y baja**
>
> Cada punto es una cadena: su NPS (horizontal) y cuánto cayeron sus compras el año siguiente (vertical). Elige qué cadenas ver (todas, las que tienen alternativa o las cautivas), activa la línea de tendencia y mira cuánto de la caída explica la nota. Toca o enfoca un punto para ver su dato. Los datos son inventados.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-lab-1

Tres cosas conviene recordar al ver este tipo de gráfico:

- **El r² es una asociación, no una causa.** Si el NPS «explica» el 51 %, no significa que subir la nota reduzca la baja en esa proporción.
- **Hay variables escondidas.** El tamaño de la cadena, su contrato, si tiene otras alternativas o su historia con el vendedor mueven la nota y la baja al mismo tiempo (los llamados **factores de confusión**, *confounders*).
- **Para afirmar una causa se necesita un experimento.** Hacer un cambio solo en un grupo de cuentas (por ejemplo, las rutas urbanas en unas ciudades y no en otras) y comparar. Se llama **prueba A/B** o piloto con control y se explica en [«Analítica de datos», capítulo 12](https://aaramirez.github.io/analitica-de-negocio/12-experimentos-ab.html) y en el curso [«Diseño de experimentos»](https://aaramirez.github.io/mate-diseno-de-experimentos/temario.html).

## Cohortes y análisis de supervivencia: cuándo se pierden los clientes y qué momento del viaje los pierde

Una película en el cine: no importa solo cuánta gente se queda al final, sino **cuándo** se va. Si se va una cuarta parte a los veinte minutos, la película tiene un problema de arranque; si se va en la última media hora, tiene uno de final. Con los clientes pasa igual: el churn de 2,0 % es un promedio de todos, y esconde **cuándo** se pierden.

Una **cohorte** (*cohort*) es el grupo de clientes que empezó en el mismo periodo, por ejemplo los que hicieron su primera compra en enero. Seguir a cada cohorte mes a mes y dibujar qué porcentaje sigue comprando da una **curva de retención** (*retention curve*). La matriz de cohortes se explica en [«Analítica de datos», capítulo 10](https://aaramirez.github.io/analitica-de-negocio/10-cohortes-embudos-canasta.html); aquí se usa para una pregunta distinta: qué momento del viaje del cliente es el que los pierde.

*Diagrama: **Dos cohortes con la misma retención al sexto mes.** Un gráfico de líneas con los meses 1 a 6 en el eje horizontal y el porcentaje de clientes que sigue comprando en el vertical. La cohorte A (altas de enero, con una promoción de bienvenida de tres meses) se mantiene en 100 % hasta el mes 3 y cae a 60 % en el mes 4. La cohorte B (altas de abril, sin promoción) baja poco a poco: 100, 90, 80, 80, 70, 60 %. Las dos terminan en 60 % en el mes 6. Una nota señala la caída del mes 3 al 4 de la cohorte A y dice que el promedio de las dos, 60 %, esconde esa caída.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-diagrama-4))

El ejemplo de la práctica de este capítulo muestra la trampa: dos cohortes de diez clientes terminan con la misma retención a seis meses, 60 %, pero una de ellas perdió de golpe 4 de sus 10 tiendas cuando terminó una promoción de tres meses. El promedio dice «60 %» en los dos casos; la curva muestra que son problemas distintos. Y el momento del viaje donde está la caída (después del mes 3, cuando el cliente vuelve al precio normal) dice qué mirar: el precio, no la entrega.

El **análisis de supervivencia** (*survival analysis*) es la versión formal de esa curva. Su estimador más conocido es el de **Kaplan–Meier**. Su ventaja es que trata bien a los clientes cuya historia **aún no termina**: una tienda que empezó hace dos meses no puede contarse como «se quedó seis meses», pero tampoco como «se fue». Se la incluye mientras se la observa y se la retira de la cuenta cuando termina la observación. Se llama **censura** (*censoring*). Sin ella, las cohortes recientes parecerían más fieles solo porque han tenido menos tiempo para irse. Con qué se hace hoy: en una hoja de cálculo para unas pocas cohortes, y en Python con la biblioteca [`lifelines`](https://lifelines.readthedocs.io/) o en R con el paquete [`survival`](https://cran.r-project.org/package=survival) cuando hay miles de clientes.

El **momento de la pérdida** es lo que une este capítulo con el mapa de viaje del [capítulo 7](https://aaramirez.github.io/voz-del-cliente/07-mapa-de-viaje.html): si las curvas caen después de la primera entrega, es la entrega; si caen cuando termina un descuento, es el precio; si caen al cuarto mes, tal vez es el producto. Un ejemplo para revisar con Tomás Quintero, el analista, sería comparar a los consumidores de la tienda en línea que compraron las Galletas de avena antes y después del cambio del cierre del paquete en junio de 2026. Es una **hipótesis**: el cambio coincide con comentarios que crecen, pero eso no prueba que las bajas se deban a él.

### Práctica (en el navegador): Retención de dos cohortes con veinte clientes

Esta práctica se hace en una hoja de cálculo en línea (Google Sheets) o en papel; no hace falta instalar nada. Son veinte tiendas de ejemplo, **inventadas**, de dos cohortes: la A empezó en enero con una promoción de bienvenida de tres meses; la B empezó en abril, sin promoción. La tabla dice cuántos meses seguidos compró cada tienda (6 quiere decir que sigue comprando en el mes 6).

| Cohorte A (enero) | Meses que compró | Cohorte B (abril) | Meses que compró |
|---|---|---|---|
| Tienda 1 | 6 | Tienda 11 | 6 |
| Tienda 2 | 6 | Tienda 12 | 6 |
| Tienda 3 | 6 | Tienda 13 | 6 |
| Tienda 4 | 6 | Tienda 14 | 6 |
| Tienda 5 | 6 | Tienda 15 | 6 |
| Tienda 6 | 6 | Tienda 16 | 6 |
| Tienda 7 | 3 | Tienda 17 | 1 |
| Tienda 8 | 3 | Tienda 18 | 2 |
| Tienda 9 | 3 | Tienda 19 | 4 |
| Tienda 10 | 3 | Tienda 20 | 5 |

1. Para cada cohorte y para cada mes del 1 al 6, cuenta cuántas tiendas siguen comprando (las que compraron **al menos** esa cantidad de meses) y divide entre 10. Eso es la retención de ese mes.
2. Calcula la retención de las veinte tiendas juntas en los meses 3 y 6.
3. Dibuja las dos curvas en una misma gráfica (en papel o con el gráfico de líneas de la hoja de cálculo).

**Qué observar:** que las dos cohortes llegan al mes 6 con la misma retención, 60 %, y que el promedio de las veinte, 60 %, no deja ver que la cohorte A pasa de 100 % a 60 % entre el mes 3 y el mes 4, mientras que la B baja de a poco. Pregúntate qué decisión distinta pide cada curva (revisar la promoción o revisar la entrega) y qué dato necesitarías para saber cuál es la causa.

## La conexión con el estado de resultados: de la mejora de un punto de satisfacción a un efecto estimado, con su rango y sin prometer una cifra

Volvamos con Valeria. Entre «un punto de satisfacción» y «dólares en el estado de resultados» hay una cadena, y cada eslabón tiene su incertidumbre:

1. **Cuántos clientes se pierden por el problema.** Las entregas fallidas son 0,5 puntos del churn mensual de 2,0 %. En un año, eso son unos **11.700 clientes** (200.000 × [1 − (1 − 0,005)¹²]).
2. **Qué parte del problema se arregla.** Las rutas urbanas no eliminan todas las entregas fallidas, solo las de las ciudades donde se aplican. Supongamos el 30 %.
3. **De esos clientes, cuántos de verdad se quedan.** El motivo declarado no es la causa segura: parte se habría ido igual. Aquí no hay un dato, hay un **rango**: entre 20 % y 60 %.
4. **Cuánto vale cada cliente que se queda.** US$245 de margen en el primer año, o US$731 de valor en el tiempo.
5. **Cómo llega al estado de resultados.** Es margen de contribución adicional, que se traduce en más ingresos y más EBITDA (*Earnings Before Interest, Taxes, Depreciation and Amortization*, utilidad antes de intereses, impuestos, depreciación y amortización); la forma de seguir esa cadena hasta el tronco financiero está en [«Árboles de valor», capítulo 2](https://aaramirez.github.io/arboles-de-valor/02-el-tronco-financiero.html).

*Diagrama: **De una mejora de entregas a dólares, con su rango.** Cinco cajas de izquierda a derecha unidas por flechas. 1) Clientes que se pierden por entregas: unos 11.700 al año. 2) Parte del problema que se arregla: 30 %. 3) De ellos, cuántos se quedan de verdad: de 20 % a 60 %. 4) Valor de cada cliente: US$245 de margen en el primer año y US$731 de valor en el tiempo. 5) Efecto: entre 700 y 2.100 clientes salvados, de US$172.000 a US$515.000 de margen el primer año, y de US$0,5 a US$1,5 millones de valor en el tiempo. Debajo, una advertencia: los eslabones 2 y 3 no están medidos; se estiman y se comprueban con un piloto.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-diagrama-5))

Con los valores de partida, el efecto es de **unos 700 a 2.100 clientes salvados al año**, con un valor central de 1.400. En margen del primer año: de **US$172.000 a US$515.000**, con un central de unos US$343.000. En valor de vida descontado: de US$0,5 a US$1,5 millones. El rango es ancho **a propósito**: es lo que de verdad se sabe.

Dos comprobaciones con las iniciativas del plan. Las rutas urbanas tienen un beneficio estimado de 360.000 al año: equivale a retener unos 1.470 clientes (360.000 ÷ 245), alrededor del 12,6 % de los 11.700 que se pierden al año por entregas; está dentro del rango, aunque no se ha comprobado. El programa de retención declara 500.000 al año: son unos 2.040 clientes (500.000 ÷ 245), cerca del 4,7 % de los 43.000 que se van al año por cualquier motivo. Tampoco son cifras absurdas, pero son **supuestos que se prueban**, no resultados.

> **Laboratorio interactivo: Valor de una mejora**
>
> Mueve cuánto del problema de entregas se arregla y entre qué valores (mínimo y máximo) estará la parte de esos clientes que de verdad se queda. Mira el rango de clientes salvados, el margen del primer año y el valor en el tiempo. El caso de partida (30 % y de 20 a 60 %) reproduce las cifras del texto.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html#06-lab-2

La respuesta de Paula a Valeria tiene tres partes. **Primera**: no hay un número para «un punto de satisfacción»; en los datos de ejemplo, un punto más de NPS se asocia con unos 0,4 puntos porcentuales menos de caída entre las cadenas que tienen alternativa (la pendiente del laboratorio), pero es una asociación y se usa como techo, no como promesa. **Segunda**: para las entregas sí hay una cadena con sus supuestos y su rango. **Tercera**: se propone medir con un piloto: rutas urbanas en unas ciudades y no en otras durante dos trimestres, y comparar el churn y las compras. Valeria no recibe una cifra, pero recibe algo mejor para presupuestar: lo que se sabe, lo que se supone y cómo se va a comprobar.

> **En la práctica.** Paula pone tres reglas por escrito, y quedan en el comité de la voz del cliente. Una: toda cifra en dólares lleva su rango y sus supuestos. Dos: «la nota subió» nunca se presenta como «la retención mejoró»; para eso se mira la baja real. Tres: un valor que depende de que la causa sea la que se declaró se valida con un grupo de control antes de entrar al presupuesto. La tercera regla retrasa dos meses una iniciativa y le ahorra a la empresa pagar por un beneficio que podría no existir.

La idea clave: **La satisfacción es una pista de la retención, no un sustituto: lo que se afirma sobre dinero se calcula con datos de baja y se muestra con su rango.**

### Pruébate

- **La encuesta de una cadena arroja NPS alto y la cadena compra menos al año siguiente. ¿Cuáles son tres explicaciones posibles que no son «la encuesta mintió»?**
  Respuesta: Que cambió el precio o la competencia, que su local cerró o se mudó (motivos que la nota no ve), o que quien contestó no es quien decide la compra.
- **¿Por qué el CLV se calcula con margen y no con ingresos?**
  Respuesta: Porque lo que le queda a la empresa es lo que sobra después de los costos variables; con ingresos se sobrestima el valor.
- **Con un margen de US$245 al año, un churn anual de 21,5 % y una tasa de descuento de 12 %, ¿cuál es el CLV simple?**
  Respuesta: 245 ÷ (0,215 + 0,12), unos US$731.
- **¿Qué es una cadena «cautiva» y por qué debilita la relación entre nota y baja?**
  Respuesta: Es una cadena que se queda por contrato o por falta de alternativa, tenga la nota que tenga: la nota no predice lo que hará, así que en el gráfico rompe la tendencia.
- **Dos cohortes terminan con 60 % de retención a seis meses. ¿Se puede decir que son iguales?**
  Respuesta: No: una puede haber perdido de golpe 4 de sus 10 tiendas en un mes preciso y la otra ir perdiéndolas poco a poco. La curva muestra cuándo, y por eso qué mirar.
- **¿Por qué no se promete un efecto fijo en dólares de «subir un punto la satisfacción»?**
  Respuesta: Porque entre la nota y el dinero hay eslabones que no se han medido (qué parte del problema se arregla, cuántos se quedan de verdad). Se da un rango con supuestos y se comprueba con un piloto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **costo de adquisición de clientes** (*Customer Acquisition Cost*, CAC) y cómo se compara con el CLV para decidir cuánto gastar en conseguir un cliente nuevo?
   Pista: busca «CAC vs CLV ratio».
2. ¿Qué es la **retención neta de ingresos** (*net revenue retention*) y en qué se diferencia de la retención de cuentas?
   Pista: busca «net revenue retention vs logo retention».
3. ¿Cómo se calcula el **WACC** que Alimentos Ejemplo usa al 12 %: qué entra de la deuda, qué del capital propio y con qué pesos?
   Pista: busca «WACC fórmula ejemplo paso a paso».
4. ¿Qué es un **modelo de riesgos proporcionales de Cox** (*Cox proportional hazards model*) y qué permite hacer con varias variables a la vez?
   Pista: busca «Cox model churn explicación».

### Para saber más

- [Wikipedia: Churn rate, tasa de cancelación (en inglés)](https://en.wikipedia.org/wiki/Churn_rate) · lectura
- [Wikipedia: Valor del tiempo de vida del cliente](https://es.wikipedia.org/wiki/Valor_del_tiempo_de_vida_del_cliente) · lectura
- [Wikipedia: Estimador de Kaplan–Meier](https://es.wikipedia.org/wiki/Estimador_de_Kaplan-Meier) · lectura
- [lifelines: análisis de supervivencia en Python (en inglés)](https://lifelines.readthedocs.io/) · referencia
- [Árboles de valor: repartir el churn](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) · curso
- [Analítica de datos para el negocio: correlación, causalidad y la paradoja de Simpson](https://aaramirez.github.io/analitica-de-negocio/07-correlacion-causalidad-simpson.html) · curso
