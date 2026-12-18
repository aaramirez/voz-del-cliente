---
titulo: "El blueprint de servicio: lo que el cliente ve y lo que la empresa hace detrás"
curso: "La voz del cliente y del usuario"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El blueprint de servicio: lo que el cliente ve y lo que la empresa hace detrás

*Paula Méndez le muestra a Federico Lagos, director de operaciones de Alimentos Ejemplo, el mapa de viaje de una cadena: la etapa 4, entrega y recepción, es donde más duele. Federico contesta lo que todo jefe de área contestaría: «El chofer entrega lo que le cargaron. Pregúntale a quien apila y a quien decide el cartón». Tiene razón, y por eso un mapa de viaje no basta. Este capítulo enseña el plano que lo completa: las capas del blueprint de servicio y las líneas que las separan, cómo se pasa del mapa al plano, cómo se leen los puntos de falla y los tiempos de espera, el lugar de los sistemas, un blueprint para un reclamo y qué cambia con la automatización y la inteligencia artificial. Harás dos laboratorios y una práctica de lectura.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html.

**Paula Méndez**, gerente de experiencia del cliente de **Alimentos Ejemplo**, cuelga en la sala de reuniones el mapa de viaje de una cadena (el del [capítulo 7](https://aaramirez.github.io/voz-del-cliente/07-mapa-de-viaje.html)). La etapa 4, **entrega y recepción**, concentra 444 de los 1.200 reclamos del tercer trimestre de 2026: cajas aplastadas y faltantes. **Federico Lagos**, director de operaciones, mira el mapa y responde sin enojo: «El chofer entrega lo que le cargaron. Si quieres saber por qué las cajas llegan aplastadas, pregúntale a quien las apila y a quien decidió el cartón». Paula se da cuenta de que el mapa le muestra a la cadena y el dolor, pero no a los responsables. Para eso necesita otro dibujo, que ponga lo que la cadena ve encima y lo que la empresa hace, debajo.

Todos los datos de este curso son **sintéticos**: la empresa, las personas y las cifras de Alimentos Ejemplo son inventadas para enseñar. Las horas de cada paso de este capítulo son supuestos ilustrativos, no mediciones, y se dicen así donde aparecen.

## El teatro: escenario, camerinos y apuntador, o por qué el cliente solo ve una parte del servicio

Cuando ves una obra de teatro, ves a los actores, el decorado y las luces. No ves el camerino donde se maquillan, a la persona que cambia el escenario en la oscuridad, ni al **apuntador**, que desde una cabina susurra la línea que alguien olvidó. Si la función sale bien, nada de eso se nota. Si un actor entra tarde o una luz no enciende, el público lo ve de inmediato, pero casi nunca sabe *quién* falló: ve la obra, no el teatro.

> **Imagínalo así.** El teatro y el servicio. Un servicio funciona igual. El **escenario** es lo que el cliente ve y toca: la confirmación del pedido, el chofer en el muelle, el portal, la factura. Los **camerinos** son la trastienda: las personas que el cliente no ve, como el almacén que arma el pedido, la logística que programa el camión y el equipo de crédito que revisa el cupo. El **apuntador y la maquinaria** son los procesos y los sistemas que hacen posible todo lo demás: el inventario, el sistema de transporte, el de pedidos. El cliente solo ve el escenario, así que cuando algo falla culpa a quien está en escena, que muchas veces no es quien falló.

*Diagrama: **El teatro y el servicio.** Cuatro filas, cada una con su pareja. El público es el cliente; el escenario es el escenario del servicio (confirmación, chofer, portal); los camerinos son la trastienda (almacén, logística, crédito); el apuntador y la maquinaria son los procesos y sistemas (inventario, transporte, pedidos). Una línea naranja, la línea de visibilidad, separa lo que se ve (arriba) de lo que no se ve (abajo).* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-1))

El **blueprint de servicio** (*service blueprint*, en español «plano de servicio») es el dibujo que pone las dos mitades en el mismo papel. Lo propuso **G. Lynn Shostack**, una ejecutiva de un banco, en la *Harvard Business Review* en 1984, en el artículo «Designing Services That Deliver» (fuente: [Wikipedia, «Service blueprint»](https://en.wikipedia.org/wiki/Service_blueprint)). M. J. Bitner, A. L. Ostrom y F. N. Morgan lo presentaron como técnica práctica de innovación en servicios en la *California Management Review* en 2008. El Nielsen Norman Group lo describe como un diagrama que visualiza las relaciones entre los componentes de un servicio (personas, objetos físicos o digitales, y procesos) ligados a los puntos de contacto de un viaje del cliente concreto (fuente: [Nielsen Norman Group, «Service Blueprints: Definition»](https://www.nngroup.com/articles/service-blueprints-definition/)).

Ya viste en el capítulo anterior que cada contacto del cliente con la empresa es un **momento de verdad**. El Nielsen Norman Group lo dice en una frase: cada vez que el cliente interactúa con el servicio, por medio de un empleado o de una tecnología, ocurre un momento de verdad en el que juzga la calidad y decide sobre futuras compras. Lo que el blueprint añade es lo que está *detrás* de cada momento.

## Las capas: acciones del cliente, escenario, trastienda y procesos de apoyo, separadas por líneas de interacción y de visibilidad

Un blueprint se lee de izquierda a derecha, como el mapa de viaje (el tiempo avanza), y de arriba abajo, de lo que el cliente ve a lo que no ve. Tiene cuatro **capas** y tres **líneas** que las separan, según el esquema del Nielsen Norman Group:

| Capa | Qué contiene | Ejemplo en el pedido de una cadena |
|---|---|---|
| **Acciones del cliente** (*customer actions*) | Lo que el cliente hace en cada etapa | Hace el pedido, recibe y revisa la mercadería, reclama |
| **Escenario** (*frontstage*) | Lo que el cliente ve de la empresa: personas, portal, aplicaciones | Atención confirma el pedido; el chofer entrega; el portal muestra el estado |
| **Trastienda** (*backstage*) | Lo que hace el personal que el cliente no ve | Finanzas revisa el cupo; almacén arma el pedido; logística programa el camión |
| **Procesos de apoyo** (*support processes*) | Los pasos y sistemas internos que sostienen todo | El sistema de pedidos, el inventario, el sistema de transporte |

Las tres líneas, según la misma fuente:

- La **línea de interacción** (*line of interaction*) separa al cliente de la empresa: es donde se encuentran.
- La **línea de visibilidad** (*line of visibility*) separa lo que el cliente ve (arriba) de lo que no ve (abajo).
- La **línea de interacción interna** (*line of internal interaction*) separa a quienes tratan con el cliente de quienes no lo hacen directamente.

Muchos blueprints añaden una fila de **evidencia física** (*evidence*): los objetos y lugares con los que alguien interactúa (la caja, el acta de recepción, el portal), que el cliente toca o ve y que forman su opinión.

*Diagrama: **Las capas con sus líneas.** Cuatro bandas de arriba abajo (acciones del cliente, escenario, trastienda y procesos de apoyo) y tres columnas de izquierda a derecha, tres momentos del pedido: el pedido, la entrega y el reclamo. Tres líneas naranja separan las bandas: la de interacción, la de visibilidad y la de interacción interna. Cada recuadro es una acción o un sistema de Alimentos Ejemplo.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-2))

Dos reglas sencillas ayudan a leerlo. **Todo lo de arriba de la línea de visibilidad lo ve el cliente** y puede juzgarlo. **Todo lo de abajo lo causa o lo evita**, y casi siempre es de un área distinta de la que da la cara. El Nielsen Norman Group señala algo que explica por qué esto importa: cada departamento suele medir su éxito por el punto de contacto que posee, y el cliente cruza muchos puntos de contacto en un solo viaje sin saber ni importarle de qué departamento es cada uno. Un área puede cumplir su meta y la empresa no cumplir la suya.

**La tecnología.** Los blueprints se arman en las mismas pizarras digitales de los mapas, que traen plantillas ([Miro](https://miro.com/templates/service-blueprint/), por ejemplo) y hay sitios que explican el método, como [Service Design Tools](https://www.servicedesigntools.org/tools/service-blueprint). Ojo: no existe un acuerdo universal sobre cómo dibujarlos: según el caso, las filas y las líneas cambian de nombre y de número.

### Práctica (en el navegador): Lee un blueprint público y busca sus líneas

No necesitas registrarte. Abre el artículo [«Service Blueprints: Definition»](https://www.nngroup.com/articles/service-blueprints-definition/) del Nielsen Norman Group, que trae el ejemplo de un blueprint de una tienda de electrodomésticos. Si prefieres otro ejemplo, abre la [plantilla de blueprint de Miro](https://miro.com/templates/service-blueprint/) o la ficha de [Service Design Tools](https://www.servicedesigntools.org/tools/service-blueprint).

1. En la imagen del ejemplo, ubica las **cuatro capas** y las **líneas** que las separan, con sus nombres.
2. Elige una **acción del cliente** (por ejemplo, la compra o la entrega) y baja con el dedo: ¿qué hace el escenario, la trastienda y el apoyo para que ocurra?
3. Cuenta cuántas acciones hay **arriba** de la línea de visibilidad y cuántas **abajo**.

**Qué observar:** la mayor parte de lo que hace posible el servicio está abajo, donde el cliente no ve. Fíjate también en que no hay un paso visible para cada acción del cliente: en el texto del artículo, la entrega de un electrodoméstico ocurre sin que el cliente vea a nadie en escena. Pregúntate cuál de esos pasos ocultos, si fallara, lo notaría el cliente antes que la empresa.

## Del mapa de viaje al blueprint: de lo que siente el cliente a lo que hace cada área

El Nielsen Norman Group presenta el blueprint como la «parte dos» del mapa de viaje: las acciones del cliente del blueprint se toman de la investigación o del mapa. La **receta** que sigue Paula tiene cuatro pasos:

1. **Elegir qué viaje y qué etapa.** Un blueprint corresponde a un viaje concreto; para un mismo servicio puede haber varios. Paula parte del mapa de la cadena y elige la etapa donde se concentra el dolor, la 4, aunque también arma uno entero para el pedido.
2. **Copiar las acciones del cliente** del mapa, en orden. Nada se inventa aquí.
3. **Preguntar «¿quién o qué hace posible esto?»** para cada acción, empezando por lo que el cliente ve (el escenario) y bajando. Se pregunta a la gente que hace el trabajo, no a sus jefes; una visita al almacén enseña más que una reunión.
4. **Anotar a cada paso el área responsable** y el sistema que usa, para poder contar los traspasos.

*Diagrama: **Del mapa al blueprint.** Arriba, las seis etapas del viaje de una cadena, con la 4, entrega, resaltada como el punto de dolor. De ella salen dos líneas hacia un panel que la abre en cuatro capas: el cliente recibe el camión y encuentra cajas aplastadas y faltantes; el chofer descarga y se firma con apuro; almacén apila y arma, y logística carga; y debajo, el inventario y el sistema de transporte. Una línea naranja marca la línea de visibilidad.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-3))

La etapa 4 abierta muestra lo que el mapa solo insinuaba. El cliente ve al **chofer** y el **muelle**. Detrás están el **almacén**, que apila y arma el pedido, y **logística**, que carga el camión y programa la ruta. Y más abajo, el **inventario** (que dice cuántas cajas hay) y el **sistema de transporte**. Las cajas aplastadas pueden nacer en cualquiera de esas capas, no solo en el chofer que las entrega.

Un blueprint completo del pedido muestra otra cosa: **cuántas manos** toca. Al armar el plano, una cuenta que casi nadie hace sale sola: los **traspasos** (*handoffs*), los pasos donde el pedido pasa de un área a otra. Cada uno es una espera y un lugar donde algo se puede perder. El primer laboratorio arma el plano del pedido con dieciséis acciones y las cuenta.

> **Laboratorio interactivo: Arma el blueprint de un pedido**
>
> Dieciséis acciones de un pedido de Alimentos Ejemplo, de «hace el pedido» a «atiende el reclamo». Toca una acción y luego la capa donde va (acciones del cliente, escenario, trastienda o procesos de apoyo), o arrástrala. Cada acción te dice si quedó en su capa. Con las dieciséis colocadas aparecen tres cuentas: los traspasos entre áreas de la empresa, los cruces entre el cliente y la empresa y los cruces de la línea de visibilidad, esta última según las capas que elegiste. Marca los dos cambios (aprobar el crédito con una regla y que el portal tome el estado del sistema de transporte) y mira cuántos traspasos se quitan.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-lab-1

Con las dieciséis acciones bien puestas, el pedido pasa por **6 traspasos entre áreas** de la empresa (de Comercial a Finanzas, de Finanzas a Atención, de Atención a Almacén, de Almacén a Logística, de Logística a Comercial y de Comercial a Logística), tiene **5 cruces** entre el cliente y la empresa y cruza **6 veces** la línea de visibilidad. Con dos cambios sencillos, que el sistema apruebe el crédito con una regla y que el portal lea el estado del sistema de transporte sin pasar por Comercial, los traspasos entre áreas bajan a **3**. No es un resultado que garantice un servicio mejor, pero sí muestra dónde buscar.

## Puntos de falla y tiempos de espera: dónde se rompe y cuánto tarda cada traspaso

Un blueprint sirve para encontrar debilidades. El Nielsen Norman Group lo llama «un mapa del tesoro» para descubrir debilidades: una mala experiencia suele deberse a una falla interna de la organización, y averiguar la causa de un problema de fondo, como datos dañados o esperas largas, es mucho más difícil que arreglar un botón roto. El plano muestra la red de dependencias y permite seguir la falla hasta su origen.

Dos términos que se agregan con frecuencia al plano, según Zeithaml, Bitner y Gremler (2006), recogidos en Wikipedia: un **punto de falla** (*fail point*) es cualquier punto del encuentro con potencial de afectar la satisfacción o la calidad; un **cuello de botella** (*bottleneck*) es un punto donde el tiempo de espera del cliente probablemente supere el promedio o lo mínimo tolerable (fuente: [Wikipedia, «Service blueprint»](https://en.wikipedia.org/wiki/Service_blueprint)). Y se anota el **tiempo** de cada paso y de cada traspaso.

Un ejemplo con la caja aplastada. Paula y **Inés Benavides**, ingeniera de alimentos del área de calidad, siguen la caja aplastada hacia atrás. La especificación de la caja se definió para el almacén (cuatro pisos) y no llegó a despacho (un proceso de apoyo). La planta empacó, almacén apiló las paletas o estibas (*pallets*), logística cargó el camión a seis pisos al cambiar la ruta, el chofer descargó y el comprador recibió cajas aplastadas. Seis pasos. Con tiempos supuestos de cada paso y **4 horas de espera** en cada traspaso entre áreas, la falla tarda **73 horas**, unos tres días, en llegar al cliente.

*Diagrama: **Una falla que viaja.** Seis pasos, de arriba abajo, desde la especificación del empaque (proceso de apoyo) hasta el comprador que recibe cajas aplastadas. A la derecha de cada paso, la hora a la que ocurre: 0, 8, 36, 44, 68 y 73 horas. Los tres traspasos entre áreas (de operaciones a almacén, de almacén a logística y de logística al cliente) suman cada uno 4 horas de espera. Una línea naranja marca la línea de visibilidad: hasta ahí el cliente no ve nada.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-4))

La columna de la derecha tiene una lección. Las primeras 44 horas de la falla transcurren **debajo de la línea de visibilidad**, donde solo la ven quienes trabajan ahí; el cliente la nota recién a las 73. Por eso un **control** (una revisión que detecta la falla) vale más cuanto más arriba esté en la cadena. Un control del límite de pisos en la orden de despacho (paso 4) la detectaría a las 44 horas, antes de que salga el camión; uno en el muelle (paso 5), a las 68, cuando el cliente ya está a punto de verla. Y el tiempo de espera importa: si cada traspaso espera 24 horas en lugar de 4, la misma falla tarda 133 horas, y más de la mitad de ese tiempo (el 54 %) es espera entre áreas, no trabajo.

Quien llega con una queja ve el síntoma («cajas aplastadas»), pero un síntoma puede tener varias causas y una causa varios síntomas. En el trimestre, la **entrega tardía** (420 reclamos) puede venir de una ruta armada sin la ventana de recepción del cliente o de un cupo de crédito que se revisa a mano. Hallar la causa de verdad, con herramientas como el Pareto y los cinco porqués, es el tema del capítulo [11](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html). Aquí basta con ver que el plano muestra por dónde pasa cada falla.

> **Laboratorio interactivo: Dónde se cae el servicio**
>
> Elige un punto de falla en la trastienda o en los sistemas (inventario desactualizado, ruta sin ventana de recepción, cupo revisado a mano, cajas apiladas a más pisos de los que resisten, precio viejo o reclamo sin registrar). El laboratorio muestra, paso a paso, cómo llega la falla hasta lo que ve el cliente, a qué hora lo nota y cuántos traspasos pasó. Mueve el deslizador de espera por traspaso y mira cuánto del tiempo es espera. Toca «Poner un control» en un paso: si queda antes de lo que el cliente ve, la falla se detecta y el cliente no se entera; si queda después, llega tarde.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-lab-2

## Los sistemas en el blueprint: pedido, inventario, transporte y facturación como filas visibles del plano

En el blueprint, los **sistemas** viven casi todos en la fila de abajo, la de procesos de apoyo, y son los que mantienen en pie lo de arriba. Para el pedido de una cadena, cuatro:

| Sistema | Lo que el cliente ve de él | Falla típica y cómo se nota |
|---|---|---|
| **Pedidos** | El precio, la confirmación y las condiciones | Precio viejo: error en la factura (120 reclamos en el trimestre) |
| **Inventario** | Las cajas que le prometieron | Cajas que ya no están: faltante en el pedido (180) |
| **Transporte** | La fecha y la hora de llegada, el estado del camión | Ruta sin la ventana de recepción: entrega tardía (420) |
| **Facturación** | La factura y el estado de su cuenta | Factura con datos distintos de lo pactado |

Cada fila del plano nombra el sistema y el área dueña. Eso ahorra una discusión larga: cuando alguien dice «el sistema se equivocó», el blueprint pregunta *cuál* y *de quién es*. Dos familias de sistemas grandes tienen curso propio. El **ERP** (*Enterprise Resource Planning*, planificación de recursos empresariales) es el sistema donde se venden, se almacenan y se facturan las cosas, y se explica en «ERP»: [de la venta al cobro](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html) e [inventario y almacenes](https://aaramirez.github.io/sistemas-erp/05-inventario-y-almacenes.html). El **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) guarda la ficha de la cadena, sus contactos y sus casos, y está en «CRM»: la [vista 360](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html) y el [servicio al cliente](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html). Este curso solo los ubica en el plano.

Hay una consecuencia práctica. Las herramientas del mercado que registran los casos de servicio (Zendesk y Freshdesk son dos ejemplos públicos) son también un sistema del plano: si el sistema de casos pierde un reclamo, la línea de atención, que está arriba de la línea de visibilidad, queda sin nada que decir. La falla «reclamo sin registrar» del segundo laboratorio es justamente esa.

## Un blueprint para un reclamo: de la queja al cierre, con sus dueños

Hasta ahora el plano siguió un pedido normal. Pero un **reclamo** es también un servicio, con sus etapas, y es el que más pesa en la memoria del cliente. Paula lo dibuja con cuatro carriles en vez de capas, porque lo que le importa es quién hace cada paso y cuándo: el cliente, atención, calidad y finanzas.

1. **Día 0.** La cadena reclama por una caja aplastada y manda una foto.
2. **Día 0.** Atención abre el caso, lo numera y le avisa el plazo. Es lo único que el cliente ve de la empresa en todo el proceso.
3. **Día 1.** Calidad revisa el lote y la foto: ¿el daño es del empaque o del transporte?
4. **Día 2.** Finanzas autoriza una nota de crédito o una reposición.
5. **Día 2.** Atención comunica la decisión.
6. **Día 2.** El cliente acepta y se cierra el caso.

El plazo total, dos días hábiles, es el que Alimentos Ejemplo se propone cumplir para los clientes comerciales (el de los consumidores es de cinco). Es una meta de este curso, no una cifra de ninguna empresa real.

*Diagrama: **El reclamo como blueprint.** Cuatro carriles (cliente, atención, calidad y finanzas) y seis pasos de arriba abajo, con el plazo de cada uno a la derecha: día 0, 0, 1, 2, 2 y 2. Una línea naranja separa a las dos áreas que el cliente ve, el propio cliente y atención, de las dos que no ve, calidad y finanzas. Los pasos 3 y 4 ocurren fuera de su vista: si se atrasan, el cliente lo único que nota es que nadie le responde.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-5))

Lo que el dibujo hace visible es **de quién es cada paso**. Si el día 2 pasa y el cliente no tiene respuesta, atención está arriba de la línea y recibe la queja, pero el atraso puede estar en calidad o en finanzas. Sin dueños y plazos por paso, nadie sabe a quién llamar. Con ellos, el caso tiene una ruta, y el atraso se puede medir y atribuir.

Esto se conecta con dos cosas del resto del curso. Para saber *por qué* ocurrió el daño, el capítulo [11](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html) enseña la causa raíz. Y para que el cliente se entere de lo que cambió por su reclamo, el capítulo [13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html) trata el cierre del ciclo. Cómo se mide el plazo y la respuesta de un centro de contacto está en «Cómo funciona un call center»: [métricas](https://aaramirez.github.io/call-center/11-metricas.html) y [omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html).

## Cómo cambia con la automatización y la IA: qué pasos pasan al sistema y cuáles deben seguir en manos de una persona

El blueprint es también una herramienta para decidir **qué automatizar**, porque deja ver cada paso con su dueño. La **inteligencia artificial** (*artificial intelligence*, IA) puede hoy confirmar pedidos, clasificar comentarios, redactar respuestas y resumir historiales. La pregunta no es qué *puede* hacer una máquina sino qué *debe*. Un criterio sencillo, tres columnas:

- **El sistema lo hace solo**: pasos repetitivos, con reglas claras, donde el error es barato y se puede deshacer. Confirmar un pedido estándar con inventario, avisar el estado del camión, numerar y guardar un caso.
- **El sistema propone y una persona decide**: pasos donde la máquina ahorra tiempo pero el juicio importa. Sugerir la respuesta a un reclamo, marcar los pedidos con riesgo de llegar tarde, resumir el historial de una cuenta.
- **Lo hace una persona**: pasos que piden criterio, empatía o responsabilidad. El reclamo de una cuenta clave con producto dañado, decidir si el daño es del empaque o del transporte y cualquier caso que toque la salud del consumidor.

*Diagrama: **Qué pasa al sistema.** Tres columnas, con tres ejemplos del blueprint de Alimentos Ejemplo en cada una: lo que el sistema hace solo, lo que propone y decide una persona, y lo que hace una persona. Debajo, el criterio: lo repetitivo, con reglas claras y reversible, va al sistema; lo que pide juicio o empatía, a una persona.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/08-blueprint-de-servicio.html#08-diagrama-6))

Tres cuidados. El primero: **automatizar un paso roto lo rompe más rápido**. Si un precio está mal en el sistema de pedidos, un portal automático lo confirma en un segundo a mil clientes. El plano se revisa antes de automatizar, no después. El segundo: **un modelo de lenguaje (*large language model*, LLM) puede equivocarse con seguridad** (inventar una cifra o una política), por eso sus respuestas a un cliente deben verificarse; el curso de [IA generativa](https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html) lo explica, y el capítulo [12](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html) lo aplica a los comentarios. El tercero: lo que se automatiza **mueve la línea de visibilidad**. Un portal que muestra el estado del camión pasa de la trastienda al escenario, y si miente, lo ve el cliente. Y cuando un paso pasa a un sistema que toca datos de personas, entran las reglas de datos personales (capítulo [14](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html)).

> **En la práctica.** Un blueprint no se dibuja una vez. Los equipos que lo usan guardan **uno por viaje clave** (el pedido, el reclamo, la devolución), con una versión «como es hoy» y otra «como queremos que sea», y lo revisan cuando cambia un sistema, una ruta o un proveedor. Cada paso lleva un dueño con nombre y, si se puede, el tiempo medido. Cuando se compra o se cambia una herramienta (un sistema de casos, un portal de pedidos), el plano ayuda a ver qué pasos cambian de lado de la línea de visibilidad antes de comprometer dinero.

La idea clave: **El cliente solo ve el escenario: para arreglar lo que ve hay que mirar la trastienda.**

### Pruébate

- **¿Qué muestra un blueprint que no muestra un mapa de viaje?**
  Respuesta: Lo que la empresa hace detrás de cada etapa: el escenario, la trastienda y los procesos y sistemas de apoyo, con el área que responde por cada uno. El mapa dice dónde duele; el blueprint, quién y qué lo causa.
- **¿Qué separa la línea de visibilidad?**
  Respuesta: Lo que el cliente ve de la empresa (arriba: personas, portal, factura) de lo que no ve (abajo: trastienda y sistemas). Arreglar lo visible casi siempre exige mirar lo de abajo.
- **¿Qué es un traspaso y por qué importa contarlos?**
  Respuesta: Un paso en que el pedido pasa de un área a otra. Cada uno es una espera y un lugar donde algo se puede perder. En el pedido del laboratorio hay 6 entre áreas y 5 cruces con el cliente.
- **Con espera de 4 horas por traspaso, una falla de caja aplastada tarda 73 horas en llegar al cliente. ¿Dónde conviene poner el control?**
  Respuesta: Lo más arriba posible de la cadena, antes de la línea de visibilidad: un control del límite de pisos en la orden de despacho detecta la falla a las 44 horas; uno en el muelle, a las 68, cuando el cliente ya casi la ve.
- **¿Qué pasos de un reclamo pueden pasar al sistema y cuáles deben seguir en manos de una persona?**
  Respuesta: Al sistema: numerar y guardar el caso, avisar el estado. Con revisión humana: sugerir la respuesta. De una persona: decidir si el daño es del empaque o del transporte y todo caso que toque la salud.
- **¿Por qué no conviene automatizar un paso roto?**
  Respuesta: Porque la automatización lo repite más rápido y a más clientes. Primero se arregla el paso en el plano; después se automatiza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **línea de implementación** o la **línea de penetración del pedido** (*line of order penetration*) que algunos blueprints agregan?
   Pista: busca «line of order penetration service blueprint».
2. ¿Qué diferencia hay entre un **blueprint de servicio** y un **diagrama de carriles** (*swimlane diagram*) de procesos?
   Pista: busca «swimlane diagram vs service blueprint».
3. ¿Qué es un **blueprint «ecosistema»** o *service ecosystem map* y cuándo se usa?
   Pista: busca «service ecosystem map service design».
4. ¿Qué es **BPMN** (*Business Process Model and Notation*) y cómo se parece o se diferencia de un blueprint?
   Pista: busca «BPMN diagrama de procesos explicado».
5. ¿Qué es un **tiempo de tolerancia** (*tolerance*) en un servicio y cómo se relaciona con un cuello de botella?
   Pista: busca «service blueprint tolerance bottleneck Shostack».

### Para saber más

- [Nielsen Norman Group, «Service Blueprints: Definition», de Sarah Gibbons (inglés)](https://www.nngroup.com/articles/service-blueprints-definition/) · artículo
- [Wikipedia: Service blueprint (inglés)](https://en.wikipedia.org/wiki/Service_blueprint) · lectura
- [Service Design Tools: Service Blueprint (inglés)](https://www.servicedesigntools.org/tools/service-blueprint) · referencia
- [Miro: plantillas de service blueprint (inglés)](https://miro.com/templates/service-blueprint/) · plantillas
- [Wikipedia: Service design (inglés)](https://en.wikipedia.org/wiki/Service_design) · lectura
