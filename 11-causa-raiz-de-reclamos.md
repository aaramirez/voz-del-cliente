---
titulo: "Análisis de causa raíz de los reclamos: del síntoma a lo que se arregla"
curso: "La voz del cliente y del usuario"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Análisis de causa raíz de los reclamos: del síntoma a lo que se arregla

*Octubre de 2026. Paula Méndez tiene sobre la mesa 1.200 reclamos de clientes comerciales del tercer trimestre y una pregunta de Marcela Bustos: «¿qué arreglamos primero?». Con Inés Benavides, de calidad, aprenderá a pasar de «el cliente se quejó» a «esto falló en el proceso». Este capítulo enseña a clasificar reclamos con un catálogo estable, a encontrar con el diagrama de Pareto los pocos motivos que pesan más, a bajar a la causa de fondo con los cinco porqués y el diagrama de Ishikawa, a comparar con reclamos por millón de cajas, a no culpar a una persona por lo que falló el proceso y a cerrar con una acción correctiva que se verifica. Harás dos laboratorios y una práctica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html.

En octubre de 2026, **Paula Méndez**, gerente de experiencia del cliente de **Alimentos Ejemplo**, cierra la hoja de cálculo del tercer trimestre: **1.200 reclamos** de clientes comerciales (cadenas, distribuidores y tiendas) entre julio y septiembre, sobre **500.000 cajas** despachadas. **Marcela Bustos**, la gerenta comercial, quiere una sola respuesta: «¿qué arreglamos primero?». **Inés Benavides**, ingeniera de alimentos del área de calidad, lleva años leyendo esos reclamos uno por uno. **Federico Lagos**, director de operaciones, ya adelantó su hipótesis: «Es el transporte, los choferes no cuidan la carga».

Este capítulo es el de los reclamos de los **clientes** (los que compran y reponen). Los comentarios de los consumidores, que son el triple y vienen en texto libre, se leen en el [capítulo 12](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html). Todas las cifras son **sintéticas**: Alimentos Ejemplo, sus personas y sus reclamos son inventados para enseñar. De dónde salen los reclamos como fuente de voz (y qué callan) es del [capítulo 4](https://aaramirez.github.io/voz-del-cliente/04-fuentes-sin-preguntar.html); aquí se parte de que ya llegaron y hay que decidir qué hacer con ellos.

## El síntoma y la enfermedad: tratar la queja no es arreglar el proceso

Un paciente llega con fiebre. Un médico puede darle algo para bajarla y mandarlo a casa; la fiebre cede, y a los dos días vuelve. Otro médico pregunta qué infección la produce, pide un examen y trata la infección: la fiebre no vuelve. Los dos hicieron algo útil, pero solo el segundo curó. La fiebre es el **síntoma** (*symptom*); la infección, la **causa raíz** (*root cause*).

> **Imagínalo así.** La fiebre y la infección. Un reclamo es la fiebre de un proceso: avisa que algo falló, pero no dice qué. Contestarlo bien (pedir disculpas, reponer la caja, hacer la nota de crédito) es bajar la fiebre, y hay que hacerlo, porque el cliente está esperando. Pero si nadie pregunta por qué falló, mañana llega otro reclamo igual. La causa raíz es lo que, si se arregla, evita que el mismo reclamo se repita.

En las empresas conviven dos trabajos distintos con los mismos reclamos, y confundirlos es el error más común:

- **Resolver el reclamo** (el ciclo interno, el que se ve en el [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html)): atender a ese cliente, con un plazo y un dueño. Es servicio al cliente.
- **Resolver la causa**: entender por qué pasó y cambiar algo para que no pase otra vez. Es mejora de procesos, y es el tema de este capítulo.

*Diagrama: **Tratar el síntoma o tratar la causa.** Arriba, el camino corto: llega el reclamo, se repone la caja o se emite la nota de crédito y el caso se cierra; el mismo reclamo vuelve el mes siguiente (cuatro veces en la figura, una por mes). Abajo, el camino largo: el reclamo, resuelto de la misma manera, además se clasifica, se agrupa con otros iguales, se busca la causa de fondo y se corrige el proceso. A la derecha, lo que cambia: en el camino corto el costo se repite cada mes; en el largo se paga una vez y la cantidad de reclamos baja.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-1))

Una cuenta con las cifras del curso muestra por qué importa. Alimentos Ejemplo tuvo **264 reclamos por caja aplastada o dañada** en un trimestre. Si cada uno se repone con una caja nueva y un flete, se paga 264 veces por un mismo error. Si se encuentra por qué las cajas llegan aplastadas y se arregla, se deja de pagar. Y está el costo que no se ve: el comprador de una cadena que recibe cajas golpeadas dos meses seguidos empieza a pensar en el otro proveedor. En «Árboles de valor» eso es una parte del churn por «entregas fallidas o incompletas», de [0,5 puntos porcentuales (pp)](https://aaramirez.github.io/arboles-de-valor/13-repartir-el-churn.html) de los 2,0 % mensuales; el cálculo en dinero es del [capítulo 6](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html).

## Clasificar el reclamo: motivo, producto, canal, cliente y gravedad, con un catálogo de motivos que no cambie cada mes

Antes de buscar causas hay que contar, y para contar hay que **clasificar**: ponerle a cada reclamo unas etiquetas fijas. Un reclamo en texto libre («llegó mal el pedido de ayer») no se puede sumar; uno clasificado sí. Cinco datos bastan para empezar:

| Dato | Pregunta que responde | Ejemplo |
|---|---|---|
| **Motivo** | ¿Qué falló? | Caja aplastada o dañada |
| **Producto** | ¿En cuál? | P03 Pasta larga |
| **Canal** | ¿Por dónde llegó o se vendió? | Cadena de supermercados |
| **Cliente** | ¿Quién? | Supermercados La Plaza, región Sur |
| **Gravedad** | ¿Cuánto daño hizo? | Moderada: se perdió un tercio de la entrega |

*Diagrama: **La ficha de clasificación de un reclamo.** A la izquierda, el reclamo tal como llegó, en las palabras del cliente: «Llegaron aplastadas las cajas de pasta larga de la entrega del lunes». Al centro, las cinco etiquetas que se le ponen: motivo, producto, canal, cliente y gravedad, cada una elegida de una lista cerrada. A la derecha, para qué sirve cada etiqueta: el motivo para el Pareto, el producto para calidad, el canal y el cliente para ventas, y la gravedad para decidir qué se atiende primero.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-2))

El corazón es el **catálogo de motivos** (*reason code list*): la lista cerrada de razones entre las que quien registra el reclamo debe elegir. De él depende todo lo demás, y por eso conviene cuidarlo. Las reglas que funcionan:

- **Pocos y claros.** Entre cinco y diez motivos de primer nivel. Alimentos Ejemplo usa seis: entrega tardía, caja aplastada o dañada, faltante en el pedido, error en la factura, producto con fecha corta y otros.
- **Que no se pisen.** Cada reclamo cae en un solo motivo, o se define de antemano cuál manda. Una caja que llegó tarde y aplastada se registra por el motivo que el cliente reclama primero, o se registra como dos reclamos.
- **Con definición escrita.** Para cada motivo, una frase que dice qué incluye y qué no, con dos ejemplos. «Entrega tardía: llegó después de la fecha confirmada al cliente. No incluye el pedido que el cliente pidió para una fecha que no se podía cumplir».
- **Que cubra casi todo.** Si «otros» pasa de un décimo de los reclamos, el catálogo se quedó corto y hay un motivo que nadie nombró. En el trimestre, «otros» es 10 %: el límite.
- **Estable.** El catálogo cambia, pero una vez por periodo (por ejemplo, cada trimestre), con una nota que dice qué se agregó o se unió y cómo se traducen los reclamos anteriores. Si cada mes aparecen nombres nuevos, no se puede comparar un mes con otro y se pierde la tendencia.

Un catálogo más detallado se arma por niveles: el motivo («entrega tardía») y, debajo, un submotivo («demora en la descarga») que ayuda a quien investiga. Lo que se cuenta en el Pareto es el primer nivel; el segundo sirve para la causa.

La **gravedad** (*severity*) merece una advertencia. Contar reclamos trata igual al que dice «llegó una hora tarde» y al que dice «encontré un cuerpo extraño en la salsa». Algunos reclamos no esperan a ningún Pareto: lo que toca la **inocuidad** (que el alimento pueda hacer daño) pasa a calidad el mismo día, sea cual sea su número. Un buen catálogo marca esos casos con una gravedad alta y una ruta propia.

Con qué se hace hoy: en un sistema de atención al cliente o de tickets (Zendesk, Freshdesk, Salesforce Service Cloud, Dynamics 365 Customer Service o el módulo de servicio de HubSpot) el motivo es un **campo desplegable** que el agente debe llenar para cerrar el caso, y a veces un campo dependiente que muestra el submotivo según el motivo elegido ([ejemplo en la ayuda de Zendesk](https://support.zendesk.com/hc/en-us/articles/4408883152794-About-custom-ticket-fields)). En una hoja de cálculo basta una columna con una lista de validación. El detalle de cómo se registran los casos en un CRM (*Customer Relationship Management*, gestión de la relación con clientes) es del curso [«CRM»](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html); el catálogo de códigos de la llamada, de [«Cómo funciona un call center»](https://aaramirez.github.io/call-center/11-metricas.html). Si los reclamos llegan en texto libre, un modelo de lenguaje puede proponer el motivo, pero una persona comprueba una muestra: el [capítulo 12](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html) enseña cómo.

## El diagrama de Pareto: los pocos motivos que concentran la mayoría de los reclamos

Con los 1.200 reclamos clasificados, Paula pide la primera tabla: cuántos hay de cada motivo.

| Motivo | Reclamos | % del total | % acumulado |
|---|---|---|---|
| Entrega tardía | 420 | 35 % | 35 % |
| Caja aplastada o dañada | 264 | 22 % | 57 % |
| Faltante en el pedido | 180 | 15 % | 72 % |
| Error en la factura | 120 | 10 % | 82 % |
| Producto con fecha corta | 96 | 8 % | 90 % |
| Otros | 120 | 10 % | 100 % |

La tabla ya dice algo, pero un dibujo lo dice mejor. El **diagrama de Pareto** (*Pareto chart*) es un gráfico de barras ordenadas de la mayor a la menor, con una línea encima que suma el porcentaje acumulado. «Otros» va siempre al final, aunque sea más grande que alguna barra, porque no es un motivo sino un cajón. Las dos primeras barras, entrega tardía y caja aplastada, suman **684 reclamos: el 57 %**. Con cuatro motivos se llega al 82 %.

*Diagrama: **Diagrama de Pareto de los reclamos del tercer trimestre de 2026.** Seis barras, de la más alta a la más baja: entrega tardía 420, caja aplastada o dañada 264, faltante en el pedido 180, error en la factura 120, producto con fecha corta 96 y «otros» 120 al final. Encima, la línea del porcentaje acumulado sube a 35 %, 57 %, 72 %, 82 %, 90 % y 100 %. Una raya punteada marca el 80 % y las dos primeras barras van resaltadas: concentran más de la mitad.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-3))

El nombre viene de Vilfredo Pareto, un economista italiano que observó que una pequeña parte de los propietarios tenía la mayor parte de la tierra. En 1941 el consultor **Joseph Juran** lo aplicó a la calidad: unos pocos problemas causan la mayoría de las pérdidas, a los que llamó «los pocos vitales» (*the vital few*), y más tarde prefirió decir «los pocos vitales y los muchos útiles» para que nadie creyera que el resto no valía nada (fuente: [Wikipedia, principio de Pareto](https://en.wikipedia.org/wiki/Pareto_principle)). El cuento popular dice «80 % de los efectos sale del 20 % de las causas», pero no es una ley: aquí son dos motivos de seis (un tercio) los que hacen el 57 %, y hay que comprobarlo siempre con los datos propios. Lo que enseña el Pareto no es la cifra, sino la **forma**: si la primera barra domina, se ataca esa; si todas miden parecido, el Pareto no ayuda y hay que cambiar la pregunta (por ejemplo, mirar por producto o por cliente).

Tres cuidados para leer el Pareto:

1. **Cuenta lo que se cuenta, no lo que duele.** Una barra alta de reclamos leves puede importar menos que una barra baja de reclamos graves. Si hay gravedad, se puede hacer un segundo Pareto que pese cada reclamo (leve 1, moderado 3, grave 10, por ejemplo) o mirar dinero en lugar de cantidad. Con pesos, el orden de las barras a veces cambia.
2. **Depende del catálogo.** Si «entrega tardía» se reparte en cuatro nombres, ninguna barra domina y parece que no hay nada que priorizar. El laboratorio de abajo lo muestra con los mismos 1.200 reclamos.
3. **Es una foto.** Un Pareto de un trimestre dice qué pasó, no qué viene. Se repite cada trimestre y se mira si las barras suben o bajan.

Con qué se hace: una tabla dinámica de una hoja de cálculo ([Google Sheets](https://support.google.com/docs/answer/1272900), Excel o LibreOffice Calc) cuenta reclamos por motivo; Excel trae además un gráfico de Pareto entre sus gráficos estadísticos ([ayuda de Microsoft](https://support.microsoft.com/en-us/office/create-a-histogram-in-excel-85680173-064b-4024-b39d-80f17ff2f4e8)); en las herramientas de inteligencia de negocios (*Business Intelligence*, BI) como Power BI, Looker Studio o Metabase es un gráfico de barras con una línea acumulada. El Pareto de clientes y productos por venta se hace igual y está en [«Analítica de datos para el negocio»](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html).

> **Laboratorio interactivo: Pareto de reclamos**
>
> Ordena los 1.200 reclamos del tercer trimestre de Alimentos Ejemplo por motivo. Mueve el corte del porcentaje acumulado para ver cuántos motivos hacen falta para llegar a él, cambia entre contar reclamos y reclamos por millón de cajas, y prueba el catálogo desordenado, donde los mismos reclamos se reparten en dieciséis nombres: mira qué le pasa al Pareto.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-lab-1

### Práctica (en el navegador): Pareto de una base pública de quejas de consumidores

Vas a mirar los motivos más frecuentes de un sector en una base pública de quejas, sin registrarte, y a juzgar si su catálogo de motivos permitiría actuar. Dos entradas públicas: la [base de quejas de consumidores (*Consumer Complaint Database*) de la autoridad financiera de Estados Unidos](https://www.consumerfinance.gov/data-research/consumer-complaints/search/), en inglés, y los [indicadores del portal Consumidor.gov.br](https://www.consumidor.gov.br/pages/indicador/geral/abrir), en portugués, que muestran reclamos por segmento y por empresa. Si la autoridad de protección al consumidor de tu país publica estadísticas de reclamos, úsala.

1. Abre una de las dos y elige un sector o producto (tarjetas de crédito, comercio electrónico, telefonía, el que prefieras).
2. Busca el desglose por motivo o problema (en la base estadounidense hay un filtro llamado *Issue*; los nombres cambian de un sitio a otro) y anota los seis motivos más frecuentes con su número.
3. Calcula en una hoja de cálculo el porcentaje de cada uno y el acumulado, y arma el Pareto.
4. Lee los nombres de los motivos y pregúntate: si fueras responsable de ese sector, ¿sabrías qué cambiar mirando solo ese motivo?

**Qué observar:** cuántos motivos concentran la mayoría (¿dos, tres, siete?), si hay un motivo tipo «otros» o «problemas varios» muy grande y si los nombres son tan generales («problemas con el servicio») que no apuntan a un proceso. Los catálogos de las bases públicas están hechos para que la autoridad pueda comparar empresas, no para que la empresa repare su proceso; tu catálogo interno debe ser más fino. Los resultados dependen del sector y de la fecha en que consultes.

## Los cinco porqués y el diagrama de Ishikawa (espina de pescado): de la causa aparente a la causa de fondo

El Pareto dice **dónde** mirar. Ahora hay que saber **por qué**. Inés toma el segundo motivo, caja aplastada, y usa dos herramientas clásicas de calidad.

La primera es la de **los cinco porqués** (*five whys*): se parte del problema y se pregunta «¿por qué?» una y otra vez, y cada respuesta se vuelve la pregunta siguiente. Taiichi Ohno la describió en Toyota como parte de su manera de buscar causas (fuente: [Wikipedia, cinco porqués](https://en.wikipedia.org/wiki/Five_whys)). El cinco no es un mandato: son las veces que hagan falta hasta llegar a algo que el proceso puede cambiar. Con las cajas, la conversación de Inés con el área de despacho va así:

1. **¿Por qué llegaron aplastadas las cajas al local?** Porque las de abajo de la paleta o estiba (*pallet*) cargaron el peso de las de arriba y se deformaron.
2. **¿Por qué cargaron tanto peso?** Porque a las rutas largas del sur los pallets salen con seis pisos de cajas, y el cartón de la caja se probó para cuatro.
3. **¿Por qué se despachan a seis pisos?** Porque al camión se lo llena a lo alto para ahorrar viajes, y nada en la orden de despacho dice cuántos pisos admite cada producto.
4. **¿Por qué no lo dice?** Porque la especificación de la caja se definió para el almacén, que apila a cuatro, y nunca llegó al área de despacho.
5. **¿Por qué nunca llegó?** Porque el cambio de ruta y de transporte no pasa por calidad, y quien cambia la ruta no sabe que hay un límite de apilado.

*Diagrama: **Cinco porqués de la caja aplastada.** Una escalera de cinco peldaños, de arriba hacia abajo. En cada peldaño, la pregunta («¿por qué?») y la respuesta, que se vuelve la pregunta del siguiente. Los dos primeros peldaños (cajas de abajo deformadas, pallets de seis pisos con cartón probado para cuatro) son causas aparentes; los tres últimos (nada en la orden de despacho, especificación hecha para el almacén, cambios de ruta que no pasan por calidad) son de proceso. Al pie, la causa de fondo en un recuadro: nadie es dueño del límite de apilado cuando cambia la ruta.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-4))

Fíjate en dónde terminó la cadena: **no en una persona, sino en un hueco del proceso**. Si Inés se hubiera detenido en el primer «por qué», habría pedido más cuidado a los choferes. Si se hubiera detenido en el segundo, habría puesto una regla de «máximo cuatro pisos». La regla sirve, pero sin el cuarto y el quinto porqué volvería a fallar el día que se cambie otra ruta. La señal para parar es que la respuesta sea algo que se pueda cambiar con una decisión de la empresa y que, si se cambia, el problema no vuelva.

El método tiene límites reales. El cinco es arbitrario, un solo hilo de preguntas puede esconder otras causas y dos personas pueden llegar a respuestas distintas. Teruyuki Minoura, ex director de compras globales de Toyota, lo criticó por ser demasiado básico para llegar a la profundidad que se necesita (fuente: la misma página de Wikipedia). La ayuda es la segunda herramienta.

El **diagrama de Ishikawa** (*Ishikawa diagram*), o **espina de pescado** (*fishbone diagram*), lo popularizó Kaoru Ishikawa en la década de 1960 (fuente: [Wikipedia, diagrama de Ishikawa](https://en.wikipedia.org/wiki/Ishikawa_diagram)). Se dibuja un pescado: la cabeza es el problema; las espinas principales son las **categorías** en las que puede estar la causa; las espinas pequeñas son las causas concretas. En manufactura se usan las **6M**: método, material, máquina, mano de obra, medio ambiente y medición ([Wikipedia, en español](https://es.wikipedia.org/wiki/Diagrama_de_Ishikawa)). Sirve para no quedarse con una sola idea y mirar todas las ramas antes de elegir.

*Diagrama: **Espina de pescado de la caja aplastada.** A la derecha, la cabeza: «264 reclamos de caja aplastada o dañada». De ella sale la espina principal, y de ella seis ramas, tres arriba y tres abajo. Método: sin límite de pisos en la orden de despacho y cambios de ruta sin pasar por calidad. Material: cartón probado para cuatro pisos. Máquina: pallets mal flejados en la línea de empaque. Mano de obra: descarga rápida en el centro de distribución del cliente. Medio ambiente: humedad en rutas largas del sur. Medición: nadie registra en qué pallet y en qué piso iba la caja. Las ramas de método y de material van resaltadas porque son las que el equipo puede cambiar.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-5))

Del pescado salen varias hipótesis; los cinco porqués las profundizan; y una comprobación las separa: ¿se puede **verificar** con datos? Inés pide ver en cuántos reclamos consta el piso del pallet en que iba la caja (poco: nadie lo registraba, ese es el hueco de medición de la figura) y hace una prueba pequeña: carga dos pallets de pasta larga, uno a cuatro pisos y otro a seis, y los lleva por la ruta del sur. Lo que se prueba, se decide; lo que solo se opina, se discute.

La causa de fondo y las ramas del pescado no son una sola cosa. Hay **causas que se arreglan hoy** (una regla de apilado en la orden de despacho, que cuesta casi nada), **causas que se arreglan con inversión** (un cartón más grueso para la ruta del sur, que cuesta por caja) y **causas que no se controlan** (la humedad). El criterio para elegir es doble: que ataque la causa de fondo y que se pueda hacer pronto y a un costo razonable. Esa es la decisión del laboratorio.

> **Laboratorio interactivo: Los cinco porqués**
>
> Sigue el reclamo de «caja aplastada» preguntando por qué cinco veces: en cada paso eliges entre tres respuestas (una culpa, una causa aparente y una causa de proceso) y ves adónde te lleva. Al final, en el diagrama de espina de pescado, eliges la rama que se puede arreglar y la plataforma te dice qué parte de los 264 reclamos esperarías evitar y a qué costo.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-lab-2

## Reclamos por millón de unidades: comparar sin que el volumen engañe

Marcela hace una pregunta razonable: «¿Supermercados La Plaza reclama más que Mercados Santa Rosa?». Mira las cifras y responde sola.

| Cadena (ilustrativo) | Reclamos | Cajas recibidas | Reclamos por millón |
|---|---|---|---|
| Supermercados La Plaza | 60 | 40.000 | 1.500 |
| Mercados Santa Rosa | 30 | 8.000 | 3.750 |

La Plaza tiene el doble de reclamos, pero es una cadena grande: recibe cinco veces más cajas. Por cada caja que recibe, la tasa de Santa Rosa es 2,5 veces la de La Plaza. Si Marcela hubiera mirado solo la columna de reclamos, habría concluido lo contrario. (Las cifras de estas dos cadenas son un ejemplo para este capítulo, no datos del curso de analítica.)

La corrección es dividir por la **exposición** (*exposure*): el número de oportunidades en que el reclamo pudo ocurrir. Para los reclamos de producto, las cajas despachadas; la regla práctica es expresar la tasa **por millón** para que las cifras sean números enteros fáciles de comparar. Con los datos del trimestre:

- 1.200 reclamos ÷ 500.000 cajas = 0,0024; por millón, **2.400 reclamos por millón de cajas** (el sector de calidad usa partes por millón, *parts per million* o PPM, y [Wikipedia describe un uso cercano en «defectos por millón de oportunidades»](https://en.wikipedia.org/wiki/Defects_per_million_opportunities)).
- La caja aplastada es 264 ÷ 0,5 millones = **528 por millón**; la entrega tardía, 420 ÷ 0,5 = **840 por millón**.

La división vale para cualquier comparación: entre trimestres (si el volumen sube un 20 %, los reclamos pueden subir un 20 % sin que nada empeore), entre regiones, entre productos o entre plantas. Lo importante es **elegir el denominador que corresponde**: para entregas tardías, entregas realizadas (no cajas); para errores de factura, facturas emitidas; para un producto, cajas de ese producto. Cada motivo tiene el suyo, y hay que decirlo en la tabla.

Dos cuidados más. Primero, **con pocos reclamos la tasa salta**: con 3 reclamos en 5.000 cajas son 600 por millón, y con 4, 800: un solo caso cambia un tercio de la cifra. Como regla práctica, no se rankea a nadie con menos de unos veinte o treinta reclamos; se espera otro trimestre o se juntan periodos. Segundo, **la tasa no reemplaza al conteo**: para decidir cuánto esfuerzo vale arreglar algo, importa cuántos reclamos hay y cuánto cuestan; la tasa sirve para comparar y para ver la tendencia.

Las ventas también tienen un denominador, y reclamar poco puede ser un mal signo: el cliente que no reclama puede ser el que se fue. El [capítulo 4](https://aaramirez.github.io/voz-del-cliente/04-fuentes-sin-preguntar.html) vuelve sobre los reclamos como fuente que no ve a quien se va sin avisar.

## Causa de proceso o culpa de una persona: por qué una cultura que castiga esconde los reclamos

Federico leyó los cinco porqués y reaccionó: «Está bien, pero alguien armó esos pallets a seis pisos». Tiene razón: alguien lo hizo. La pregunta es qué se hace con ese dato.

Imagina dos respuestas. En la primera, la empresa identifica al operario, lo amonesta y pone una nota en su hoja de vida. Pasan dos cosas. La primera: el siguiente operario hará lo mismo, porque nada en el proceso cambió (la orden de despacho sigue sin límite). La segunda, peor: todos aprenden que **un reclamo trae castigo**, y la próxima vez que alguien vea cajas mal armadas, no dirá nada. Con el tiempo el ciclo se rompe en el origen: los reclamos disminuyen en el papel porque se esconden, no porque se arreglen.

En la segunda respuesta, la empresa pregunta qué condiciones hicieron razonable armar un pallet a seis pisos: la presión de llenar el camión, la ausencia de una regla, la falta de una hoja con límites por producto. Cambia esas condiciones, y le agradece al operario que lo haya contado.

Esa segunda actitud tiene nombre: **cultura justa** (*just culture*). Dice que los errores suelen ser producto de una organización mal diseñada y no solo de las personas que están al final de la cadena, y que la pregunta posterior a un incidente es «¿qué falló?» y no «¿quién fue?». **No es lo mismo que no culpar a nadie**: una cultura justa distingue entre el error honesto (se arregla el proceso y quizá se capacita), el atajo que el sistema premia (se arregla el incentivo) y la conducta negligente o dolosa (sí tiene consecuencias). El primer desarrollo completo del concepto fue de James Reason, en su libro *Managing the Risks of Organizational Accidents* (1997), y se aplica en aviación, salud e industria (fuente: [Wikipedia, cultura justa](https://en.wikipedia.org/wiki/Just_culture)).

Hay una pregunta que ayuda a decidir si algo es de proceso o de una persona: **si pusiera en el mismo lugar, con las mismas condiciones, a otra persona razonable, ¿habría pasado lo mismo?** Si la respuesta es sí, es del proceso. Cuando un problema se repite con distintos operarios, choferes o agentes, casi seguro es del proceso.

El tema importa para este curso porque la **voz del cliente solo llega si quien la recibe se atreve a pasarla**: la agente de la línea de atención que registra «caja aplastada» para el mismo chofer tres veces, el mercaderista que fotografía una góndola mal surtida, el jefe de logística que admite un error de ruta. Si registrar un reclamo expone a un colega, se registra menos o se registra con otro nombre. Por eso el [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html) advierte contra premiar o castigar al personal por la nota que sacan, y por eso el análisis de causa raíz en Alimentos Ejemplo termina con un proceso y un dueño, no con un culpable.

> **En la práctica.** Federico propuso, y Paula aceptó, una regla para las reuniones de reclamos: el informe nunca dice quién; dice **qué paso falló, con qué condiciones y qué cambia**. El nombre de una persona solo aparece si hay una conducta, no un error, que tratar, y entonces se trata aparte con recursos humanos. En el primer mes, el número de reclamos de caja dañada registrados por el equipo de despacho subió, porque los empezaron a declarar. Subir era una buena noticia: el proceso empezaba a ver lo que antes no veía.

## Del reclamo a la acción correctiva y a su verificación: quién la hace, para cuándo y cómo se comprueba que funcionó

Encontrar la causa no arregla nada. Falta la **acción correctiva** (*corrective action*): un cambio concreto en el proceso para eliminar la causa y que el problema no vuelva. En los sistemas de gestión de la calidad se la llama así cuando atiende un problema que ya ocurrió; si evita uno que podría ocurrir en otro lugar, es una **acción preventiva** (*preventive action*), y las dos juntas se conocen en la industria como CAPA (fuente: [Wikipedia, acciones correctivas y preventivas](https://en.wikipedia.org/wiki/Corrective_and_preventive_action)).

Una acción correctiva útil tiene cinco partes:

1. **El problema y la causa de fondo**, en una frase cada uno («264 reclamos de caja aplastada; el límite de pisos no está en la orden de despacho»).
2. **La acción**, concreta y verificable («agregar a la orden de despacho el máximo de pisos por producto y rechazar cargas que lo superen»). «Concientizar al personal» no cuenta como acción.
3. **El dueño**: una persona con nombre y cargo, que no es «operaciones» ni «calidad».
4. **La fecha**: cuándo estará hecha.
5. **El indicador de verificación**: qué número se mirará, y cuánto debe cambiar, para saber si funcionó.

*Diagrama: **Del reclamo a la acción verificada.** Un ciclo en cinco pasos: clasificar y contar, buscar la causa de fondo, definir la acción con dueño y fecha, aplicarla y medir de nuevo. Del último paso, una flecha vuelve al principio: si el indicador mejora, se cierra la acción; si no, se reabre la causa. A la derecha de cada paso, la herramienta del capítulo (catálogo de motivos, Pareto, cinco porqués y espina de pescado, ficha de acción, reclamos por millón) y, debajo, el ejemplo de la caja aplastada.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html#11-diagrama-6))

La parte que más se olvida es la última: la **verificación**. Una acción que se hizo no es una acción que funcionó. Para Alimentos Ejemplo, el reclamo de caja aplastada tuvo 528 por millón de cajas en el tercer trimestre; la acción inmediata, la regla de pisos en la orden de despacho, se aplicó el 30 de noviembre de 2026. El indicador es ese mismo número, medido en el primer trimestre de 2027 y comparado con el del tercero de 2026. Una meta ilustrativa: bajar de 528 a menos de 260 por millón (la mitad). Se compara por millón y no por cantidad, por lo que se explicó antes; y se compara en el mismo grupo de rutas, el sur, donde se concentró el problema. Si el número baja, la acción se cierra; si no, la causa de fondo estaba mal y se vuelve al pescado. Una cautela: con unos cientos de reclamos, una variación de un par de decenas puede ser azar. Por eso se busca una caída clara y sostenida durante más de un periodo, no la de un solo mes.

Esta ficha es la unidad que alimenta el ciclo externo del [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html): de los 12 problemas recurrentes del tercer trimestre, tres llegaron a cambios aprobados, y la caja aplastada del sur terminó, entre otros, en el cambio «cajas reforzadas para el sur». La regla de pisos y el refuerzo son dos pasos de la misma ficha. El primero, la **acción inmediata**, es la regla en la orden de despacho: es barata, ataca la causa y ya está aplicada. El segundo, las **cajas reforzadas para el sur**, cubre las rutas largas donde la regla no basta y es uno de los tres cambios aprobados del trimestre (capítulo 13).

> **En la práctica.** En la primera reunión del comité de la voz del cliente, en enero de 2027, Paula presenta la ficha de la caja aplastada: problema (264 reclamos, 528 por millón), causa de fondo (nadie es dueño del límite de apilado cuando cambia la ruta), acción inmediata (límite de pisos por producto en la orden de despacho, a cargo del jefe de logística y aplicada el 30 de noviembre de 2026), segundo paso (cajas reforzadas para el sur) y verificación (reclamos por millón en las rutas del sur en el primer trimestre de 2027). Una hoja, cinco renglones, y todos entienden qué se hizo, quién lo hizo y cómo sabrán si funcionó.

La idea clave: **Un reclamo bien clasificado vale más que cien reclamos bien contestados: el primero se arregla una vez, los segundos se repiten.**

### Pruébate

- **¿En qué se parece un reclamo a la fiebre?**
  Respuesta: En que avisa que algo anda mal, pero no dice qué. Resolver el reclamo baja la fiebre; encontrar y arreglar la causa raíz cura, y evita que el mismo reclamo vuelva.
- **¿Qué cinco datos se le ponen a un reclamo para clasificarlo y cuál de ellos hay que cuidar más?**
  Respuesta: Motivo, producto, canal, cliente y gravedad. El motivo, porque de su catálogo depende el Pareto: tiene que ser corto, sin traslapes, definido por escrito, con «otros» pequeño y estable de un periodo a otro.
- **En el Pareto de Alimentos Ejemplo, ¿qué concentran los dos primeros motivos? ¿Es la regla 80/20?**
  Respuesta: 684 de 1.200 reclamos, el 57 %. No es exactamente 80/20: es una regularidad que a veces se cumple con otros números, y hay que comprobarla con los datos propios.
- **La Plaza tiene 60 reclamos y Santa Rosa 30. ¿Quién reclama más?**
  Respuesta: Depende de las cajas. Con 40.000 y 8.000 cajas recibidas, La Plaza reclama 1.500 por millón y Santa Rosa 3.750: la pequeña tiene una tasa 2,5 veces mayor.
- **¿Por qué parar los cinco porqués en el primero o el segundo está mal?**
  Respuesta: Porque se queda en la causa aparente: pedir más cuidado a los choferes o poner una regla de pisos sin saber por qué nadie la conocía. La causa de fondo es la que, si se cambia, el problema no vuelve.
- **¿Qué tiene que tener una acción correctiva para poder cerrarse?**
  Respuesta: Una acción concreta, un dueño con nombre, una fecha y un indicador de verificación. Se cierra solo si el indicador mejora; si no, se reabre la causa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las **7 herramientas básicas de la calidad** y cuáles de ellas usaste en este capítulo sin que se nombraran?
   Pista: busca «seven basic tools of quality» y «siete herramientas de la calidad Ishikawa».
2. ¿Qué es un **análisis de modo y efecto de fallas** (*failure mode and effects analysis*, FMEA, o AMEF en español) y en qué se diferencia de buscar la causa de un reclamo que ya ocurrió?
   Pista: busca «FMEA failure mode and effects analysis explicación».
3. ¿Qué es el **diagrama de afinidad** y cómo ayuda a agrupar causas escritas en notas adhesivas?
   Pista: busca «affinity diagram».
4. ¿Qué es la **distribución de Poisson** y por qué sirve para decidir si una variación del número de reclamos es azar?
   Pista: busca «distribución de Poisson conteo de eventos raros».
5. ¿Qué dice la norma ISO 9001, de la Organización Internacional de Normalización (*International Organization for Standardization*, ISO), sobre las no conformidades y las acciones correctivas?
   Pista: busca «ISO 9001 cláusula 10.2 no conformidad y acción correctiva».

### Para saber más

- [Wikipedia: principio de Pareto (en inglés)](https://en.wikipedia.org/wiki/Pareto_principle) · lectura
- [Wikipedia: diagrama de Ishikawa](https://es.wikipedia.org/wiki/Diagrama_de_Ishikawa) · lectura
- [Wikipedia: los cinco porqués (en inglés)](https://en.wikipedia.org/wiki/Five_whys) · lectura
- [Wikipedia: cultura justa (en inglés)](https://en.wikipedia.org/wiki/Just_culture) · lectura
- [Wikipedia: acciones correctivas y preventivas (en inglés)](https://en.wikipedia.org/wiki/Corrective_and_preventive_action) · lectura
