---
titulo: "Plataformas, CRM y datos personales: con qué se hace y bajo qué reglas"
curso: "La voz del cliente y del usuario"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Plataformas, CRM y datos personales: con qué se hace y bajo qué reglas

*Paula Méndez, gerente de experiencia del cliente de Alimentos Ejemplo, ya sabe qué escuchar, cómo medir y qué cambiar. Le falta decidir con qué herramientas y bajo qué reglas. Gabriela Ferreyra, la jefa de datos, le hace una pregunta que frena la compra de cualquier plataforma: ¿tenemos permiso para unir estos datos? Este capítulo recorre las herramientas con que se recoge, une y analiza la voz del cliente (de un formulario gratuito a una plataforma de experiencia), cómo se conecta cada comentario con su cliente, cómo se arman tableros y alertas, y qué hay que cuidar con los datos personales, sobre todo cuando un modelo de lenguaje externo entra en la cadena. Harás dos laboratorios y dos prácticas con páginas públicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html.

Una mañana de diciembre de 2026, **Paula Méndez** reúne a tres personas en una sala de **Alimentos Ejemplo** (una empresa ficticia, como sus datos). **Andrea Salas** trae la encuesta de las Arvejas en conserva: 120 respuestas, hechas en un formulario gratuito y guardadas en una hoja de cálculo que circula por correo. **Tomás Quintero** trae su tablero: cruza reclamos con entregas, pero no sabe a qué cliente corresponde cada comentario de la tienda en línea. Y **Gabriela Ferreyra**, jefa de datos y gobierno del dato, escucha y hace una sola pregunta: «Antes de comprar nada: ¿para qué recogimos cada dato, quién dijo que podíamos usarlo así y dónde están las copias?». Paula entiende que la decisión de herramientas no es primero de tecnología. Es de **qué se une, con qué permiso y con qué reglas**.

Este capítulo es el de cierre del curso en lo práctico. Todo lo que viste (encuestas, reclamos, reseñas, el mapa de viaje, el análisis de texto, el ciclo con sus dueños) corre hoy sobre herramientas, entre ellas el **CRM** (*Customer Relationship Management*, el sistema que guarda la ficha de cada cliente). Las marcas que verás son **ejemplos públicos del mercado**: el curso no recomienda ni compara productos, y lo que dice de cada uno es lo que anuncia su página pública.

## Formularios gratuitos y hojas de cálculo: dónde empieza casi todo programa y cuándo se queda corto

Imagina el cuaderno de un tendero. Anota quién le fía, qué pidió y qué reclamó. Con treinta clientes, ese cuaderno es perfecto: nadie necesita explicarle nada a nadie. Con trescientos, el tendero ya no encuentra el apunte de marzo; con tres mil, dos empleados anotan lo mismo con letra distinta. Un formulario con una hoja de cálculo es ese cuaderno: barato, rápido y suficiente, hasta que deja de serlo.

> **Imagínalo así.** El cuaderno del tendero. Es la mejor herramienta para empezar, porque cuesta casi nada y se aprende en una tarde. Se queda corto cuando el número de clientes, de fuentes y de personas que lo usan crece más de lo que una persona puede tener en la cabeza. La señal de que llegó el momento de cambiar no es que el cuaderno sea malo: es que los apuntes ya no se encuentran, no se cruzan y nadie sabe cuál es la versión buena.

Los formularios son la puerta de entrada de casi todos los programas. **Google Forms** y **Microsoft Forms** vienen con las suites de oficina que muchas empresas ya tienen. **LimeSurvey** es un programa de encuestas que puede instalarse en servidores propios, y **KoboToolbox** se diseñó para recoger datos en campo, incluso sin conexión, algo útil para quien visita tiendas. Para una encuesta puntual, como la de las Arvejas de Andrea, esto basta: se crea el formulario, se comparte el enlace, las respuestas caen en una hoja y se leen.

Pero cada programa que crece choca con las mismas paredes, y la figura las muestra como una escalera:

*Diagrama: **La escalera de herramientas.** Tres escalones. Abajo, el formulario con su hoja de cálculo (Google Forms, Microsoft Forms, LimeSurvey, KoboToolbox): barato y rápido, para una encuesta puntual. En el medio, una plataforma de gestión de la experiencia (Qualtrics, Medallia, InMoment, SurveyMonkey), que junta varios canales, analiza texto y lanza alertas. Arriba, la plataforma conectada con el CRM, el centro de contacto, la tienda en línea y los datos operativos, donde cada voz tiene un cliente. A la derecha de cada escalón, qué lo hace quedarse corto: copias sueltas, ninguna alerta, ninguna conexión con la ficha del cliente.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-diagrama-1))

- **Copias sueltas.** La hoja se descarga, se manda por correo, se edita. A los tres meses hay cuatro versiones y una de ellas incluye nombres y correos en el escritorio de alguien. Es un riesgo de datos personales, no solo de orden.
- **Sin cruce.** El formulario conoce la respuesta, pero no sabe a qué cliente pertenece ni qué le pasó con sus entregas.
- **Sin alertas ni plazos.** Una nota de 2 queda esperando hasta que alguien abra la hoja. El ciclo interno del [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html) necesita que el sistema avise.
- **Sin permisos finos.** O se comparte la hoja entera o no se comparte: no se puede enseñar al gerente de ventas solo lo de su región.
- **Trabajo manual.** Con diez mil comentarios, limpiar y clasificar a mano deja de ser un fin de semana y se vuelve un empleo.

Una regla útil: **empieza por el formulario y la hoja, y sube de escalón cuando el costo de las paredes sea mayor que el de la herramienta**. Muchos programas buenos funcionaron un año con formularios mientras aprendían qué querían medir.

## Plataformas de gestión de la experiencia (*Experience Management*, XM): Qualtrics, Medallia y otras, como ejemplos del mercado

Una **plataforma de gestión de la experiencia** (*Experience Management*, **XM**) es un programa, casi siempre en la nube, que junta en un solo lugar lo que se hace con la voz del cliente: recoger respuestas por varios canales, leer texto, mostrar tableros y activar acciones. Son ejemplos públicos **Qualtrics**, **Medallia**, **InMoment** y, más cerca de las encuestas, **SurveyMonkey**. Lo que las distingue de un formulario no son las preguntas, sino lo que viene después de la respuesta.

Estas son las funciones que sus páginas públicas suelen anunciar y que conviene reconocer:

| Función | Qué hace | Dónde la usa Alimentos Ejemplo |
|---|---|---|
| Recoger | Encuestas por correo, mensaje, código QR (el cuadrado que se escanea con el celular) o dentro de la tienda en línea, con lógica de preguntas | La encuesta de relación con las 500 cuentas clave |
| Unir canales | Trae reclamos, reseñas, chats y llamadas transcritas al mismo lugar | Los 1.200 reclamos comerciales y los 3.600 comentarios de consumidores |
| Analizar texto | Clasifica por tema y por sentimiento con apoyo de inteligencia artificial (IA, *artificial intelligence*; [capítulo 12](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html)) | El tema «empaque» y su crecimiento |
| Tableros | Muestra la nota y los temas por región, producto o cliente | El tablero de Tomás |
| Alertas y flujos | Abre un caso y avisa a un dueño cuando pasa algo | Un NPS (*Net Promoter Score*, puntaje neto de recomendación) bajo de una cuenta clave que dispara una llamada en 2 días |
| Integrar | Se conecta con el CRM, el centro de contacto y otras bases | Lo que viene en las siguientes secciones |

Sus páginas públicas son una buena fuente de vocabulario y sirven para comparar lo que **anuncian**, pero no dicen cómo funciona cada una en tu empresa. Dos cuidados al leerlas. Primero, **separa recoger de analizar**: algunas plataformas son fuertes en encuestas y flojas en texto, y otras al revés. Segundo, **separa lo que existe de lo que se promete con IA**: un panel que «detecta emociones» merece la misma pregunta de validación del capítulo 12, con una muestra revisada a mano.

### Práctica (en el navegador): Dos plataformas de experiencia, lado a lado

Vas a comparar lo que dos plataformas anuncian en su propia página. Es una práctica de lectura: no necesitas registrarte, instalar nada ni escribir tus datos.

1. Abre la página pública de dos plataformas de experiencia del cliente, por ejemplo Qualtrics (`https://www.qualtrics.com/`) y SurveyMonkey (`https://www.surveymonkey.com/`). Si prefieres otras (Medallia, InMoment), también sirven; algunas bloquean el acceso automático, pero se abren bien en un navegador.
2. En cada una, busca las secciones de productos o soluciones y anota las funciones que anuncia, en una tabla de dos columnas.
3. Marca cada función en una de las columnas: **recoger** (encuestas y formularios), **analizar** (texto, tableros, predicciones) o **actuar** (alertas, flujos de casos).
4. Busca en cada sitio las palabras «integraciones» o «conectores», «IA» y «privacidad» o «seguridad», y anota qué dicen.

**Qué observar:** cuáles recogen más y cuáles analizan más, cuáles se integran con un CRM y con qué lo nombran, y cuáles hablan de IA y de datos personales (dónde se guardan, qué certificaciones citan). Fíjate en qué **no** dicen: casi ninguna página dice cuánto cuesta ni qué pasa con tus datos si te vas. Lo que veas depende del día y del país desde el que entres, porque estas páginas cambian a menudo.

## El CRM y la ficha del cliente: unir cada comentario con quien lo escribió (a fondo en «CRM»)

La pregunta más cara de la voz del cliente es **«¿de quién es este comentario?»**. Un reclamo que dice «llegó tarde» vale poco; el mismo reclamo ligado a **Supermercados La Plaza**, con sus últimas diez entregas, su NPS y su historial de compra, vale mucho. Esa unión se hace en el **CRM** (*Customer Relationship Management*, gestión de la relación con el cliente), el sistema que guarda la **ficha del cliente**. Ejemplos públicos del mercado son **HubSpot**, **Salesforce**, **Dynamics 365** y **Zoho**. Cómo se arma el CRM, qué campos tiene la ficha y la vista de 360 grados se enseñan en el curso de [CRM](https://aaramirez.github.io/sistemas-crm/02-vista-360-e-integracion.html); aquí solo importa lo que la voz del cliente le pide.

Lo que se pide es una **llave**: un identificador común, como un código de cliente, que aparezca igual en cada fuente. Sin llave, la encuesta, el reclamo y la entrega son tres islas.

*Diagrama: **Una llave, una vista.** En el centro, la ficha de Supermercados La Plaza, identificada con un código de cliente. A su alrededor, cuatro fuentes que llegan a ella gracias a ese código: la encuesta de relación (su NPS), los reclamos de la línea de atención, las entregas de los sistemas operativos y los comentarios de sus compradores en la tienda en línea, que llegan solo cuando el comprador tiene cuenta. Una línea punteada separa lo que se une por persona de lo que solo puede unirse por producto o por región.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-diagrama-2))

Aquí aparece, otra vez, la diferencia entre **cliente** y **usuario**. Las cuatro cadenas, los distribuidores y las tiendas tienen ficha: son clientes con código. Pero la familia que se come las Galletas de avena casi nunca tiene una: compra en un supermercado y no deja datos. Su voz llega como reseña o llamada, sin código. Hay dos maneras honestas de tratarla: **ligarla al producto, la región o el canal**, no a una persona (suficiente para saber que el cierre del paquete falla), o **ligarla a la cuenta** solo en la tienda en línea, donde el consumidor sí tiene cuenta y dio permiso.

Tres reglas para que la unión funcione. Un **código único por cliente**, que el CRM, el sistema de atención y la tienda en línea compartan; los nombres y correos escritos a mano producen duplicados. **Contacto aparte de cuenta**: en una cadena hay una cuenta y varias personas (el comprador, el gerente de un local); el comentario es de una persona y la relación es de la cuenta. Y **registrar el permiso junto al dato**: la ficha debe decir si la persona aceptó que la contacten para encuestas o promociones. Si quieres ver qué decide el CRM sobre el servicio y sobre conocer al cliente, el curso de CRM tiene capítulos de [servicio al cliente](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html) y de [conocer al cliente](https://aaramirez.github.io/sistemas-crm/18-conocer-al-cliente.html).

## Integración con el centro de contacto, el comercio en línea y los datos operativos: una sola vista por cliente

Un programa suele alimentarse de cuatro familias de fuentes, con sistemas distintos:

- **Encuestas y formularios** (el escalón uno o dos de la escalera).
- **Centro de contacto**: los casos y las llamadas, en sistemas de atención como **Zendesk** o **Freshdesk**, con la grabación y la calidad que explica el curso de [call center](https://aaramirez.github.io/call-center/07-grabacion-y-calidad.html) y las conversaciones por chat y redes que une su capítulo de [omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html).
- **Comercio en línea y analítica de uso**: pedidos, reseñas y lo que la gente hace en la página, con herramientas como **Google Analytics**, **Microsoft Clarity** y **Hotjar**.
- **Datos operativos**: las entregas, las facturas y los inventarios, que viven en el **ERP** (*Enterprise Resource Planning*, el sistema que lleva la operación). Cómo nacen está en el curso de [ERP](https://aaramirez.github.io/sistemas-erp/03-de-la-venta-al-cobro.html).

Integrar es hacer que esos sistemas se hablen. Hay tres formas, de la más artesanal a la más sólida: **exportar y cargar** un archivo cada semana (simple, con retraso y error humano); un **conector** que viene ya hecho entre dos productos (la mayoría de las plataformas anuncian los más comunes); o una **interfaz de programación** (*API*, *Application Programming Interface*) a medida, que mueve los datos solos y casi en tiempo real. Con cualquiera, lo decisivo es la llave de la sección anterior.

*Diagrama: **Arquitectura de un programa.** De izquierda a derecha, cuatro fuentes (encuestas y formularios, centro de contacto, tienda en línea y analítica de uso, datos operativos del ERP) llegan a la plataforma de experiencia, que las ordena y analiza el texto; la plataforma se une con el CRM mediante el código de cliente, y el CRM y la plataforma alimentan un tablero con alertas. Abajo, las personas que reciben cada salida: el responsable de la cuenta, el equipo de producto y el comité del programa.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-diagrama-3))

Es fácil armarlo mal: conectar todo con todo, sin la llave, y obtener una vista que parece completa y está llena de huecos. El laboratorio te deja probarlo: conecta, en el orden correcto, y mira qué le pasa a la ficha de una cadena cuando falta una conexión.

> **Laboratorio interactivo: Arquitectura de un programa**
>
> Conecta cuatro fuentes con la plataforma, la plataforma con el CRM y el CRM con el tablero, y activa la llave común (el código de cliente). Mira qué datos aparecen en la ficha de Supermercados La Plaza y qué falta cuando se rompe una conexión. Prueba también qué pasa si conectas un paso sin haber hecho el anterior.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-lab-1

Lo que el laboratorio enseña es de método: una integración se prueba **con un cliente conocido**. Antes de dar por bueno un tablero, se toma una cuenta, se miran sus reclamos, su nota y sus entregas en el sistema de origen, y se comprueba que el tablero dice lo mismo. Es lo que haría Tomás un viernes.

## Tableros y alertas: de la nota que baja a la persona que debe llamar (el diseño de tableros, en «Tableros de indicadores»)

Un **tablero** (*dashboard*) muestra el estado de los indicadores de un vistazo. Los hay en las propias plataformas de experiencia y en herramientas generales de inteligencia de negocios (*Business Intelligence*, BI), como **Looker Studio** o **Power BI**. El curso de [Tableros de indicadores](https://aaramirez.github.io/tableros-de-indicadores/temario.html), todavía en preparación (por ahora solo tiene su temario), enseña a diseñarlos. Aquí interesa lo propio de la voz del cliente: un tablero que solo mira hacia atrás informa; uno que **dispara una acción** sirve.

Una **alerta** (*alert*) es una regla que vigila los datos y avisa a una persona. Su estructura tiene cuatro partes, y casi todos los fracasos vienen de que falta una:

1. **Condición**: qué tiene que pasar. «Una cuenta clave con dos entregas tardías en un mes y un NPS de 6 o menos.»
2. **Destinatario**: quién recibe el aviso, con nombre o puesto. El responsable de la cuenta, no «el equipo».
3. **Plazo**: cuánto tiene para actuar. «Dos días hábiles», el mismo del ciclo interno.
4. **Registro**: dónde queda anotado qué se hizo.

Ejemplo con la cadena de ejemplo: mientras Supermercados La Plaza tenga un reclamo suelto de entrega, su responsable de cuenta lo ve en el tablero cada semana. La alerta salta cuando se junta una combinación que suele anticipar un problema grave: reclamos repetidos, una nota baja y un pedido que no llegó. La persona que debe llamar recibe el aviso con la ficha abierta.

Cuidado con dos excesos. El primero es la **fatiga de alertas**: si el sistema avisa de todo, la gente deja de leer. Se ajusta la regla hasta que cada aviso exija una acción, y si una alerta se ignora tres veces, se cambia o se apaga. El segundo es el **tablero sin dueño**: veinte gráficos que nadie decide mirar. Un tablero del programa tiene pocos indicadores, los del [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html) y los de la nota, y quien los mira cada mes.

## Datos personales y consentimiento en América Latina, en general: finalidad, minimización, derechos del titular y conservación; ejemplos de leyes como la LGPD de Brasil y la Ley 1581 de Colombia (a fondo en «Protección de datos»)

Hasta aquí, la voz del cliente se ha tratado como información. Es también **información de personas**: un nombre en una reseña, un correo en una encuesta, una voz en una grabación. Una **persona identificable** (que se puede reconocer directa o indirectamente) hace que el dato sea **dato personal** (*personal data*), y su uso tiene reglas. Los **datos de una empresa** (un pedido de una cadena) no son personales, pero **el nombre y el correo de quien reclama en esa cadena sí lo son**. Esta sección no es asesoría jurídica y no reemplaza a quien lleva el tema en tu empresa (en Alimentos Ejemplo, Gabriela): da el mapa general.

Casi todas las leyes de la región comparten cuatro ideas. Para saber cómo se ven en una ley concreta, el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html) las explica a fondo.

- **Finalidad** (*purpose*): se recoge un dato **para algo concreto y se le dice a la persona**. Un correo dado para recibir la factura no sirve, en general, para ofrecer promociones sin otro permiso. La Ley 1581 de 2012 de Colombia lo pone entre sus principios: el tratamiento debe obedecer a una finalidad legítima que se informa al titular.
- **Minimización** (*data minimization*): se recoge y se guarda **lo necesario**, no «por si acaso». Si para medir la satisfacción de una entrega no hace falta el número de documento, no se pregunta. La ley de Brasil (**LGPD**, *Lei Geral de Proteção de Dados*, Ley General de Protección de Datos, Ley 13.709 de 2018) lo llama principio de necesidad.
- **Derechos del titular** (*data subject rights*): la persona puede saber qué hay de ella, corregirlo, pedir que se borre y retirar su permiso. En la Ley 1581 están en su artículo 8; el curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) los recorre. Para la voz del cliente significa que, cuando alguien escribe «borren mis datos», debe existir un procedimiento y alguien que lo haga en todas las copias, incluida la hoja de cálculo.
- **Conservación y seguridad** (*retention*, *security*): los datos se guardan **mientras sirvan a la finalidad** y se protegen contra accesos indebidos. La LGPD dice que los datos se eliminan cuando termina su tratamiento, con excepciones. Un comentario de 2019 con nombre y correo, que ya nadie usa, es un riesgo sin beneficio.

A diciembre de 2026, las leyes de la región difieren en detalles: Brasil tiene una autoridad nacional (la **ANPD**, *Autoridade Nacional de Proteção de Dados*, Autoridad Nacional de Protección de Datos), Colombia la Superintendencia de Industria y Comercio, y cada país su propia ley y su propio calendario. El curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/11-leyes-en-el-mundo-y-la-region.html) compara siete países de América Latina. Lo que sigue vale como mapa, no como respuesta legal.

Qué significa todo esto para un programa de voz del cliente, en la práctica. Tres hábitos:

- **Aviso claro al recoger**: «Usamos tus respuestas para mejorar el servicio y, si lo pides, para contactarte». Dos frases, no dos páginas.
- **Un campo de permiso** en la ficha: si aceptó que lo contacten, si aceptó promociones, desde cuándo.
- **Un plazo de conservación** por tipo de dato, escrito: las encuestas con identidad, un tiempo; las grabaciones, otro; los datos agregados sin identidad, más largo. El plazo lo fija la finalidad y la ley de tu país.

La práctica siguiente te lleva a la fuente: lee qué dice la ley de tu país.

### Práctica (en el navegador): Qué dice la ley de tu país sobre un comentario

Vas a leer, sin registrarte, el resumen público de la ley de protección de datos personales de tu país y a buscar dos respuestas concretas. Es una lectura, no una consulta legal.

1. Busca el sitio de la autoridad de datos personales de tu país. Ejemplos: la ANPD de Brasil (`https://www.gov.br/anpd/pt-br`) o la Superintendencia de Industria y Comercio de Colombia (`https://www.sic.gov.co/`), que publican guías y resúmenes. Si tu país es otro, busca «autoridad de protección de datos» y el nombre de tu país.
2. Busca un resumen de la ley (una guía para ciudadanos o para empresas) y, si quieres ver el texto, el de la Ley 1581 de 2012 de Colombia está en el sitio del Senado (`http://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html`) y el de la LGPD en el de la Cámara de Diputados de Brasil (`https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-norma-pl.html`).
3. Responde por escrito: ¿qué derechos tiene la persona sobre su comentario, su correo o su grabación? ¿Cuánto tiempo puede guardarlos la empresa y quién lo fija?
4. Anota también si la ley habla de enviar datos a otro país o a un proveedor externo.

**Qué observar:** qué derechos aparecen (conocer, corregir, suprimir, retirar el permiso) y cómo se piden, si la ley fija un plazo de conservación o lo deja a la finalidad, y qué dice de los proveedores y de las transferencias. Es normal que el plazo no sea un número: muchas leyes dicen «mientras dure la finalidad». Lo que encuentres depende de tu país y puede haber cambiado.

## Encuestas, grabaciones y modelos de lenguaje: qué se puede enviar a un servicio externo, qué se anonimiza y qué no se guarda

Cuando un modelo de lenguaje clasifica comentarios (el [capítulo 12](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html) lo explica), el texto **sale de tu empresa** hacia un servicio externo. Es un envío de datos a un tercero, con todo lo que eso implica. La misma pregunta vale para una plataforma de encuestas en la nube, para el sistema que transcribe las grabaciones y para cualquier proveedor de analítica. Tres cosas hay que preguntarse **antes** de enviar:

1. **¿Identifica a alguien?** Un comentario que dice «el paquete no cierra» no. Uno que dice «soy Marta Pérez, vivo en la calle…, mi teléfono es…» sí.
2. **¿La finalidad permite este uso?** Quien aceptó que lo contacten para resolver un reclamo no aceptó, por eso, que un servicio externo lea su texto.
3. **¿Qué hace el proveedor con el dato?** Dónde lo guarda, si lo conserva, si lo usa para entrenar sus modelos y bajo qué contrato.

La respuesta casi siempre es **anonimizar antes de enviar**: quitar nombres, correos, teléfonos, direcciones y números de documento del texto, y reemplazarlos por una etiqueta («[NOMBRE]»). Pero cuidado: quitar el nombre no siempre anonimiza. Una reseña que dice «la gerente del local de la calle 5 de La Plaza me gritó» sigue señalando a alguien. La diferencia entre **pseudonimizar** (cambiar el nombre por un código, que se puede revertir) y **anonimizar de verdad** (que no se pueda volver a la persona) es el tema del curso de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).

*Diagrama: **Antes de enviar un texto a un servicio externo.** Cuatro preguntas en fila. Primera: ¿el texto identifica a alguien? Si no, sigue; si sí, pasa a quitar identificadores. Segunda: ¿se quitaron nombres, correos, teléfonos y documentos, y no quedan datos que señalen a la persona? Tercera: ¿la finalidad lo permite y hay contrato con el proveedor sobre qué hace con el dato y si lo guarda o lo usa para entrenar? Cuarta: ¿se envió solo lo necesario? Si alguna respuesta es no, el texto se queda dentro de la empresa o se rehace. Una excepción: las grabaciones de voz no salen sin transcribirse y anonimizarse.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-diagrama-4))

Tres casos concretos de Alimentos Ejemplo:

- **Encuestas.** Una encuesta anónima real (sin nombre ni correo) puede ir a un clasificador externo con poco cuidado, siempre que el texto libre no incluya nombres. Una con correo es dato personal: se quita el correo antes.
- **Grabaciones.** Una llamada a la línea de atención contiene una voz, y a veces datos de pago o de salud que la persona dijo en voz alta. No se envía el audio a un servicio externo. Si se quiere analizar, se transcribe dentro de la empresa, se anonimiza la transcripción y se envía eso, con contrato.
- **Reseñas públicas.** Que una reseña sea pública no la convierte en libre para cualquier uso: se puede leer y contar, pero armar perfiles de las personas o ofrecerles productos por haber escrito algo es otra finalidad.

Lo que **no se guarda**: lo que no hace falta (el audio después de transcribir y revisar, los datos de pago dichos en una llamada, el texto crudo con identificadores cuando ya se tiene el tema). Guardar menos reduce el daño si algo se filtra.

> **Laboratorio interactivo: ¿Puedo usar este dato?**
>
> Elige un dato de cliente, una finalidad y si la persona fue informada de esa finalidad al recoger el dato. Verás si hay permiso, si hay que anonimizar antes y qué riesgo queda si lo usas igual. Prueba con la grabación de una llamada enviada a un modelo de lenguaje externo, y con el correo de una encuesta usado para ofrecerle un producto.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-lab-2

El laboratorio es una **guía de pensamiento general**, no una respuesta legal: la regla exacta depende de la ley de tu país y del contrato con tus proveedores. Lo que sí deja es el reflejo: antes de usar, preguntar «¿para qué lo recogimos?», «¿lo dijimos?» y «¿hace falta que lleve nombre?».

## Comprar o armar: criterios de elección y la dependencia del proveedor

Con todo lo anterior, la pregunta de Paula es «¿qué hacemos?». Hay tres caminos: **seguir con formularios y hojas de cálculo** (el escalón uno), **contratar una plataforma de experiencia** (el escalón dos o tres) o **armar una solución propia** con piezas (un formulario, una base de datos, un tablero, scripts de clasificación). Ninguno gana siempre.

*Diagrama: **Tres caminos y seis criterios.** Una tabla con tres columnas (formulario y hoja, plataforma contratada, solución propia) y seis filas (cuánto cuesta empezar, qué tan rápido arranca, cuánto se integra, quién mantiene, qué tan fácil es llevarse los datos y qué tan fácil es cumplir con las reglas de datos). Cada celda dice alto, medio o bajo con texto, no solo con color. La plataforma gana en integración y alertas; el formulario, en costo de arranque y facilidad de salida; la solución propia, en control y en esfuerzo de mantenimiento.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html#14-diagrama-5))

Los criterios que Paula lleva al comité:

- **Para qué**: ¿qué decisión no podemos tomar hoy y esta herramienta nos permitiría tomar? Si no hay respuesta, no se compra.
- **Volumen y canales**: ¿cuántos comentarios al mes y de cuántas fuentes? Con 120 respuestas por encuesta, un formulario basta; con miles de comentarios en cuatro canales, no.
- **Integración**: ¿se conecta con el CRM, el centro de contacto y el comercio en línea que ya usamos, con la llave de cliente?
- **Costo total**: la licencia (que suele crecer con el número de respuestas, usuarios o módulos), pero también la implementación, el tiempo de quien la mantiene y la capacitación.
- **Datos y reglas**: dónde se guardan, qué dice el contrato sobre el uso de los datos y si ayuda a cumplir la ley de tu país (permisos, borrado, accesos por rol).
- **Quién la mantiene**: una solución propia depende de una persona o un equipo; si se va, se va el conocimiento.

Y el criterio que más se subestima: la **dependencia del proveedor** (*vendor lock-in*). Cuanto más vive la voz del cliente dentro de una plataforma, más difícil y caro es irse. La salida se prepara antes de entrar: pregunta **cómo se exportan los datos**, en qué formato (un archivo CSV (*Comma-Separated Values*, texto con columnas separadas por comas) o una API abierta es mejor que un informe en PDF), si la exportación incluye el texto, las etiquetas y la historia, y qué pasa con tus datos al terminar el contrato. Conserva en la empresa **la llave de cliente, el libro de códigos y las definiciones de los indicadores**: aunque cambies de plataforma, tu forma de entender tu programa se queda. Y conviene un acuerdo escrito con el proveedor que diga que los datos son tuyos y que los borrará cuando lo pidas.

La recomendación de Paula al comité, en tres líneas: mantener los formularios para encuestas puntuales; pilotear una plataforma solo con las cuentas clave, donde las alertas dan retorno; y no firmar nada sin la llave de cliente, la validación de Gabriela y un plan de salida. Es una decisión revisable cada año.

> **En la práctica.** Antes de firmar, Gabriela le pide a cada proveedor las mismas cinco respuestas por escrito: dónde se guardan los datos, cuánto tiempo, si se usan para entrenar modelos, cómo se exportan y cómo se borran al terminar. Una de las dos plataformas que Paula miraba no contestó la quinta. Con eso, la decisión se aplazó un trimestre. No fue una pérdida de tiempo: fue la única pregunta que podía cambiar el contrato.

La idea clave: **La herramienta recoge y ordena, pero lo que hace útil al programa es unir cada voz con su cliente, con permiso y con una finalidad clara.**

### Pruébate

- **¿En qué momento un formulario con hoja de cálculo se queda corto?**
  Respuesta: Cuando aparecen copias sueltas con datos personales, no se pueden cruzar las respuestas con el cliente, no hay alertas ni plazos, no hay permisos finos y la clasificación a mano consume demasiado tiempo.
- **¿Por qué un comentario necesita una «llave» para ser útil en el CRM?**
  Respuesta: Porque sin un identificador común (como el código de cliente) en la encuesta, el reclamo y la entrega, no se puede unir lo que dijo con lo que le pasó. Con la llave, la ficha muestra todo junto.
- **¿Por qué la voz del consumidor de las galletas casi nunca llega con código de cliente, y qué se hace?**
  Respuesta: Porque compra en un supermercado y no deja datos. Se liga al producto, la región o el canal, y solo se liga a una cuenta en la tienda en línea, donde sí tiene cuenta y dio permiso.
- **¿Qué cuatro partes tiene una alerta útil?**
  Respuesta: Una condición, un destinatario con nombre o puesto, un plazo y un registro de lo que se hizo.
- **Un comentario dice «soy Marta Pérez, mi correo es…, el paquete no cierra». ¿Se puede mandar tal cual a un modelo de lenguaje externo?**
  Respuesta: En general no: identifica a una persona. Antes hay que quitar el nombre y el correo (y revisar que no queden datos que la señalen) y confirmar que la finalidad y el contrato con el proveedor lo permiten.
- **¿Qué diferencia hay entre una integración por API y exportar un archivo cada semana?**
  Respuesta: La exportación es manual, con retraso y riesgo de error humano; la API mueve los datos sola y casi en tiempo real, y exige que haya una llave común para unirlos.
- **¿Qué diferencia hay entre pseudonimizar y anonimizar?**
  Respuesta: Pseudonimizar cambia el nombre por un código y se puede revertir; anonimizar de verdad impide volver a la persona. Por eso quitar el nombre no siempre anonimiza.
- **¿Qué es la dependencia del proveedor y cómo se reduce?**
  Respuesta: Es que irse de una herramienta cueste demasiado porque los datos y las definiciones viven dentro de ella. Se reduce exigiendo exportación en formatos abiertos, conservando la llave de cliente y el libro de códigos en la empresa y escribiendo el borrado de datos en el contrato.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **acuerdo de tratamiento de datos** (o contrato con un encargado del tratamiento) y qué cláusulas debería tener con un proveedor de encuestas en la nube?
   Pista: busca «contrato de encargado del tratamiento de datos cláusulas».
2. ¿Qué es un **webhook** y en qué se diferencia de consultar una API cada cierto tiempo?
   Pista: busca «webhook vs polling explicado».
3. ¿Qué es la **k-anonimidad** (*k-anonymity*) y por qué quitar el nombre no basta para que nadie sea identificable?
   Pista: busca «k-anonimidad explicación ejemplo».
4. ¿Qué es la **transferencia internacional de datos** y por qué algunas leyes la limitan cuando el proveedor está en otro país?
   Pista: busca «transferencia internacional de datos personales».
5. ¿Qué es una **evaluación de impacto en la protección de datos** y cuándo la piden algunas leyes antes de usar IA con datos de clientes?
   Pista: busca «evaluación de impacto protección de datos personales».

### Para saber más

- [Autoridad Nacional de Protección de Datos de Brasil (ANPD)](https://www.gov.br/anpd/pt-br) · autoridad, en portugués
- [Ley 1581 de 2012 de Colombia, en el sitio del Senado](http://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html) · texto de la ley
- [Superintendencia de Industria y Comercio de Colombia](https://www.sic.gov.co/) · autoridad
- [Wikipedia: minimización de datos (data minimization, en inglés)](https://en.wikipedia.org/wiki/Data_minimization) · lectura
- [Wikipedia: dependencia del proveedor (vendor lock-in, en inglés)](https://en.wikipedia.org/wiki/Vendor_lock-in) · lectura
