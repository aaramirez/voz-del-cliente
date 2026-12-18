---
titulo: "Leer miles de comentarios: codificación, temas, sentimiento y modelos de lenguaje"
curso: "La voz del cliente y del usuario"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Leer miles de comentarios: codificación, temas, sentimiento y modelos de lenguaje

*Andrea Salas, de mercadeo, tiene 3.600 comentarios de consumidores del tercer trimestre y una sospecha: algo pasa con el paquete de las Galletas de avena. Paula Méndez y Tomás Quintero quieren contarlo con números, no con la impresión de quien leyó los primeros cien. Este capítulo enseña a convertir texto libre en datos: un libro de códigos con definiciones, el acuerdo entre dos personas que codifican, las técnicas clásicas de temas y de sentimiento, los modelos de lenguaje, sus riesgos y la validación humana que permite creerles. Harás tres laboratorios y una práctica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html.

En octubre de 2026, **Andrea Salas**, coordinadora de mercadeo de **Alimentos Ejemplo**, le dice a **Paula Méndez**: «En las reseñas de las Galletas de avena veo cada vez más gente quejándose del paquete: dicen que ya no cierra. Pero leí unas cien, no sé si es un patrón o me tocaron esas». El tercer trimestre dejó **3.600 comentarios de consumidores**: reseñas de la tienda en línea, llamadas a la línea de atención, el chat y las redes. Nadie los va a leer todos con cuidado, y quien lea los primeros cien se queda con la impresión del primer mes. **Tomás Quintero**, el analista, propone lo que hace este capítulo: **convertir el texto en datos**, con ayuda de la inteligencia artificial (IA, *artificial intelligence*): poner a cada comentario un tema, contar y seguir en el tiempo, y comprobar con una muestra que los números son confiables.

Todo es **sintético**: la empresa, las personas, los comentarios y las cifras son inventados para enseñar. Los reclamos de los clientes comerciales (las cadenas, que llegan clasificados por un catálogo de motivos) son del [capítulo 11](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html); aquí se trata de texto libre. De dónde salen las reseñas y las redes como fuente es del [capítulo 4](https://aaramirez.github.io/voz-del-cliente/04-fuentes-sin-preguntar.html), y el funcionamiento de los modelos de lenguaje, de [«IA generativa»](https://aaramirez.github.io/ia-generativa/05-texto.html).

*Diagrama: **Del texto libre al número.** De izquierda a derecha, cinco pasos. Los 3.600 comentarios del trimestre (reseñas, línea de atención, chat y redes) se leen para armar un libro de códigos de seis temas; se etiqueta cada comentario con un tema, a mano o con una máquina; se comprueba el acierto con una muestra revisada por personas; se cuenta cuántos hay de cada tema y cómo cambia mes a mes; y se decide qué mirar. Debajo de cada paso, qué se obtiene: definiciones claras, una etiqueta por comentario, un acierto con su margen, un gráfico por tema y un problema para investigar con calidad, como el cierre de las galletas.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-1))

## Un libro de códigos: leer comentarios y ponerles etiquetas con definiciones claras

Un bibliotecario recibe mil libros sin clasificar. Si cada uno los acomoda a su manera, un libro de cocina terminará en «salud» y otro en «hogar», y nadie los encontrará. Necesita primero un **sistema de clasificación**: secciones con nombre, una regla para cada una y ejemplos. Con los comentarios pasa lo mismo, y ese sistema se llama **libro de códigos** (*codebook*).

> **Imagínalo así.** El bibliotecario y sus secciones. Un libro de códigos es la lista de temas (los **códigos**, *codes*) con los que se etiqueta el texto, con una definición, lo que incluye, lo que no y un ejemplo de cada uno. Sin él, cada lector etiqueta con su criterio y los números dependen de quién leyó. Con él, dos personas distintas (o una persona y una máquina) pueden llegar al mismo resultado.

En la investigación cualitativa a esto se le llama **codificar** (*coding*): asignar etiquetas a fragmentos de texto, y al conjunto, **análisis de contenido** (*content analysis*, [Wikipedia](https://en.wikipedia.org/wiki/Content_analysis)). Alimentos Ejemplo usa un libro de seis temas, que salió de leer una muestra de comentarios y agrupar lo que se repetía:

| Tema | Qué incluye | Qué no incluye |
|---|---|---|
| **Empaque** | Cierre, tamaño, material, apertura, que el envase se rompa o se vea mal | Que el pedido en línea llegue golpeado por el transporte (es entrega) |
| **Sabor y calidad** | Gusto, textura, frescura, producto en mal estado, comparación con antes | El precio, aunque lo mencionen juntos |
| **Precio** | Que cueste mucho o poco, subidas, ofertas, la cantidad por lo que se paga | Que no haya producto (es disponibilidad) |
| **Entrega en línea** | Demora, pedido incompleto o equivocado, trato del repartidor en la tienda en línea | Los productos que faltan en el supermercado |
| **Disponibilidad en tienda** | Que no se encuentre o se agote en el supermercado o en la tienda de barrio | Los pedidos en línea (son entrega) |
| **Otros** | Atención, publicidad, elogios sin tema, y todo lo que no cabe en los cinco anteriores | — |

*Diagrama: **Una ficha del libro de códigos.** Se muestra la ficha del tema «Empaque» como molde de las seis. De arriba abajo: el nombre del código; su definición en una frase; lo que incluye, en tres viñetas; lo que no incluye y a qué otro código va; dos comentarios de ejemplo (uno claro y uno de frontera) y la regla de desempate cuando un comentario habla de dos temas. Al lado, la lista de los seis códigos con la cantidad de comentarios de cada uno en el trimestre.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-2))

Tres decisiones del libro de códigos que conviene tomar antes de etiquetar:

- **Un tema por comentario o varios.** Con uno solo (el principal) los conteos suman 100 % y son fáciles de leer; con varios se capta que un comentario hable del sabor y del precio, pero los porcentajes ya no suman. Alimentos Ejemplo usa el **tema principal**, y un segundo tema opcional que se anota aparte.
- **Un código «Otros» pequeño** y una revisión periódica de lo que cae ahí. Si «otros» crece, hay un tema nuevo por nombrar. En el trimestre es el 14 %.
- **Versión y fecha.** El libro se ajusta (como el catálogo de motivos del [capítulo 11](https://aaramirez.github.io/voz-del-cliente/11-causa-raiz-de-reclamos.html)), pero cada cambio queda anotado, para que un conteo de este trimestre se pueda comparar con el anterior.

Con qué se hace hoy: la etiqueta se anota en una hoja de cálculo (una columna de «tema» con lista desplegable); se hace dentro de las herramientas de atención y de reseñas, como un campo de etiqueta del ticket; o la propone una plataforma de experiencia (Qualtrics, Medallia y otras ofrecen análisis de texto y temas automáticos dentro de su producto; ver [Qualtrics](https://www.qualtrics.com/)). El [capítulo 14](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html) las compara.

### Práctica (en el navegador): Un libro de códigos de cinco etiquetas

Vas a leer veinte reseñas públicas de un producto y a etiquetarlas con un libro de códigos que tú armas. Necesitas una hoja de cálculo (Google Sheets, Excel en línea o LibreOffice) y una página pública de reseñas sin registro: la ficha de una aplicación en Google Play o la página de un producto de una tienda en línea que uses. Para estudio personal: no copies nombres de usuarios ni las publiques.

1. Elige un producto con comentarios variados y copia veinte reseñas en una columna de la hoja, sin los nombres de quienes las escribieron.
2. Lee las primeras diez y define cinco etiquetas (por ejemplo: calidad, precio, entrega, atención y otros). Escribe al lado una definición de una línea de cada una.
3. Agrega una columna «tema» con una lista desplegable (en Google Sheets, menú Datos y Validación de datos) y etiqueta las veinte reseñas.
4. Marca con otro color las que dudaste entre dos temas y las que no cupieron en ninguno.
5. Ajusta el libro (une, parte o renombra una etiqueta) y revisa si las dudosas se resuelven.

**Qué observar:** qué comentarios caben en dos temas (casi siempre los que mezclan precio con calidad o entrega con producto), cuáles no caben en ninguno (señal de un tema que falta) y qué cambiarías del libro de códigos. Probablemente tu primera versión de las definiciones era demasiado corta: la segunda vez escribe también lo que cada etiqueta **no** incluye.

## Codificar a mano y medir si dos personas están de acuerdo (acuerdo entre codificadores)

Un libro de códigos solo funciona si no depende de quién lo aplica. La comprobación es sencilla: dos personas etiquetan los mismos comentarios por separado, sin hablar, y se mide cuánto coinciden. Es el **acuerdo entre codificadores** (*inter-coder agreement* o *inter-rater reliability*).

La medida más simple es el **porcentaje de acuerdo**: de cada cien comentarios, en cuántos coincidieron. Pero engaña, porque aun sin entender nada habría coincidencias por azar, sobre todo si un tema es muy frecuente. La medida que lo corrige es el **kappa de Cohen** (*Cohen's kappa*), propuesto por Jacob Cohen en 1960 en la revista *Educational and Psychological Measurement* (fuente: [Wikipedia, kappa de Cohen](https://es.wikipedia.org/wiki/Coeficiente_kappa_de_Cohen)). En palabras: **cuánto acuerdo hay por encima del que habría por azar, como fracción del máximo posible**.

Un ejemplo con cien comentarios y una sola pregunta, «¿habla del empaque?», contestada por Andrea y por Tomás:

|  | Tomás: sí | Tomás: no | Total |
|---|---|---|---|
| **Andrea: sí** | 30 | 6 | 36 |
| **Andrea: no** | 4 | 60 | 64 |
| **Total** | 34 | 66 | 100 |

Coincidieron en 30 + 60 = 90 de 100: **90 % de acuerdo**. Ahora, ¿cuánto acordarían por azar? Andrea dice «sí» el 36 % de las veces y Tomás el 34 %; por azar coincidirían en «sí» el 0,36 × 0,34 = 12,2 % y en «no» el 0,64 × 0,66 = 42,2 %, en total **54,5 %**. El kappa es (90 − 54,5) ÷ (100 − 54,5) = **0,78**. Es decir: de todo el acuerdo que se podía conseguir más allá del azar, consiguieron el 78 %.

*Diagrama: **Del acuerdo al kappa.** A la izquierda, la tabla de dos por dos de Andrea y Tomás sobre cien comentarios: 30 sí-sí, 6 y 4 desacuerdos, 60 no-no. En el centro, las tres cuentas: acuerdo observado 90 %, acuerdo esperado por azar 54,5 % y kappa 0,78. A la derecha, una escala de cero a uno con las franjas de Landis y Koch (hasta 0,20 leve, 0,21 a 0,40 regular, 0,41 a 0,60 moderado, 0,61 a 0,80 sustancial, más de 0,80 casi perfecto) y el 0,78 marcado en «sustancial».* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-3))

Para leer el número, la referencia clásica es la de Landis y Koch (1977): de 0,61 a 0,80 es acuerdo «sustancial» y más de 0,80, «casi perfecto». Pero esa escala es una convención sin demostración, y conviene leerla como orientación (la propia página de Wikipedia lo advierte). En la práctica, un kappa de 0,6 o menos en un libro de códigos es señal de que las definiciones son vagas, no de que alguien lea mal. El remedio es siempre el mismo: sentarse a ver los desacuerdos, reescribir la definición y volver a probar. Con más de dos personas, o con datos faltantes, se usa una medida emparentada, el **alfa de Krippendorff** ([Wikipedia](https://en.wikipedia.org/wiki/Krippendorff%27s_alpha)).

Con qué se hace hoy: el kappa se calcula en una hoja de cálculo con las fórmulas de arriba, o con una línea de Python en la biblioteca scikit-learn ([`cohen_kappa_score`](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html)). Y la misma cuenta sirve para medir el acuerdo entre una persona y una máquina, que es lo que hace el primer laboratorio.

## Temas, palabras clave y agrupación automática: lo que hacen las técnicas clásicas

Antes de los modelos de lenguaje, el texto se procesaba con tres técnicas que siguen en uso porque son baratas, rápidas y explicables.

**1. Reglas con palabras clave.** Una lista de palabras por tema: si el comentario dice «paquete», «cierre» o «bolsa», va a empaque; si dice «precio», «caro» o «cuesta», a precio. Se arma en una hora, se explica en un minuto y se puede auditar. Su problema es el de siempre: no entiende. «No es caro» cae en precio como «es carísimo»; «el cierre» puede ser de un paquete o de un local; y lo que se dice sin las palabras previstas («subieron el precio» pero «pagas lo mismo por menos») se escapa.

**2. Frecuencia de palabras.** Contar qué palabras aparecen más, y ponderar para que no dominen las comunes. La ponderación más conocida es **TF-IDF** (*term frequency–inverse document frequency*, frecuencia del término por frecuencia inversa en los documentos): una palabra pesa más si es frecuente en este comentario y rara en el resto, de modo que «el» no pesa y «cierre» sí (la idea es de Karen Spärck Jones, de 1972; [Wikipedia](https://en.wikipedia.org/wiki/Tf%E2%80%93idf)). De ahí salen las nubes de palabras y las listas de «términos que más crecen este mes», útiles para descubrir temas nuevos aunque no para etiquetar con precisión.

**3. Agrupación y modelos de temas.** En lugar de dar las categorías de antemano, se deja que un algoritmo agrupe los comentarios parecidos (la **agrupación**, *clustering*, como en k-means, que reparte los comentarios en un número k de grupos de modo que cada uno quede cerca del centro de su grupo; la misma idea que en el [capítulo de segmentación](https://aaramirez.github.io/analitica-de-negocio/09-segmentar-pareto-rfm.html) de analítica, pero con texto) o que descubra los temas que mejor explican las palabras (los **modelos de temas**, *topic models*, como LDA, *latent Dirichlet allocation*, asignación latente de Dirichlet, de Blei, Ng y Jordan, 2003; [artículo original](https://jmlr.org/papers/v3/blei03a.html)). El resultado son grupos de palabras («paquete, cerrar, zipper, abrir, galletas») a los que una persona debe ponerles nombre, igual que con los segmentos. Sirven para **explorar**; para **contar** hace falta el libro de códigos. Un modelo de temas más reciente, BERTopic, junta la agrupación con representaciones de texto de modelos de lenguaje (Grootendorst, 2022; [artículo](https://arxiv.org/abs/2203.05794)).

*Diagrama: **Tres maneras de ponerle tema a un comentario.** Tres columnas con las mismas cinco filas. Reglas de palabras clave: parte de una lista que tú escribes, sale una etiqueta de tu libro, es rápida y explicable pero rígida. Agrupación automática: parte de los textos sin categorías, salen grupos sin nombre que una persona debe nombrar, sirve para explorar. Modelo de lenguaje: parte del libro de códigos escrito en una instrucción, sale una etiqueta con evidencia, entiende el contexto pero puede inventar y hay que validarlo. La última fila dice qué conviene: reglas para lo simple y estable, agrupación para descubrir, modelo de lenguaje para lo complejo y con validación.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-4))

> **Laboratorio interactivo: Etiqueta tú, etiqueta la máquina**
>
> Lee veinte comentarios de consumidores de Alimentos Ejemplo y etiqueta cada uno con uno de los seis temas del libro de códigos. Luego compara tu resultado con el de un clasificador de palabras clave (con sus reglas a la vista) y con la referencia del equipo: mira en cuáles discrepan, quién tiene razón y cuánto acuerdo hay entre tú y la máquina. Con el interruptor puedes mandar a revisión humana los casos en que la máquina duda.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-lab-1

## Sentimiento: positivo, negativo y neutro, y por qué la ironía, el idioma y el sector lo confunden

El **análisis de sentimiento** (*sentiment analysis*) asigna a un texto una polaridad: positivo, negativo o neutro, a veces con un puntaje ([Wikipedia](https://es.wikipedia.org/wiki/An%C3%A1lisis_de_sentimiento)). Es lo que usan los tableros de redes para pintar un semáforo, y es tentador: parece una nota para cada comentario sin que nadie haya llenado una encuesta.

La versión clásica funciona con un **diccionario** (*lexicon*): una lista de palabras con su carga («excelente» +, «roto» −) y una suma. Una de las más conocidas, VADER (*Valence Aware Dictionary and sEntiment Reasoner*), se publicó para inglés y redes sociales en 2014 (Hutto y Gilbert; [repositorio](https://github.com/cjhutto/vaderSentiment)), y el lector del segundo laboratorio es una versión simplificada. Los modelos modernos aprenden de textos ya etiquetados o se piden a un modelo de lenguaje, y mejoran mucho, pero heredan varios de los mismos problemas:

- **La negación.** «No está nada mal» es un elogio contenido; sumar «mal» da negativo. Los diccionarios modernos miran las palabras anteriores para invertir, pero no siempre alcanzan.
- **La ironía y el sarcasmo.** «Qué rapidez: solo dos semanas para recibir mi pedido» es una queja con una palabra positiva. Es el problema más difícil, porque la señal está en lo que no se dice.
- **El idioma y la región.** Un diccionario en español de un país no sabe que «chévere», «bacán» o «padrísimo» son elogios en distintos países, ni que algunas palabras cambian de sentido entre regiones. Y los comentarios mezclan idiomas, abreviaturas, emojis y faltas de ortografía.
- **El sector.** «Blanda» es un defecto en una galleta y una virtud en un pan de molde. Un diccionario general no lo sabe.
- **Lo mixto.** «Buen sabor, pero llegó tarde y roto» tiene un elogio del producto y una queja de la entrega. Un solo puntaje por comentario los mezcla y borra los dos mensajes.
- **Lo que no tiene palabras de emoción.** «No volveré a comprar esta marca» es lo más grave que puede decir un cliente y no contiene ninguna palabra positiva ni negativa de la lista.

Un cuidado de fondo: el sentimiento mide el **tono**, no el **tema**. Que el 30 % de los comentarios sea negativo no dice qué arreglar; que «empaque» crezca sí. Por eso este curso cuenta primero temas y deja el sentimiento como un complemento: el tema dice de qué se habla, el sentimiento, con qué ánimo, y lo más útil es la combinación («empaque, negativo»). Y se valida igual que lo demás, con una muestra leída a mano.

> **Laboratorio interactivo: Sentimiento engañado**
>
> Doce frases de clientes de Alimentos Ejemplo pasan por un lector de sentimiento sencillo, basado en un diccionario de palabras. Enciende y apaga tres mejoras (manejo de negaciones, expresiones regionales y vocabulario del sector) y cuenta cuántas acierta en cada combinación. Elige una frase y mira cómo se calcula su puntaje palabra por palabra: encontrarás las que ninguna mejora arregla.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-lab-2

## Modelos de lenguaje (*LLM*, *Large Language Models*): clasificar, resumir y proponer temas en miles de comentarios

Un **modelo de lenguaje de gran tamaño** (*large language model*, LLM) es un programa entrenado con enormes cantidades de texto que, dada una instrucción, produce texto como respuesta. Los modelos de lenguaje se estudian en [«IA generativa»](https://aaramirez.github.io/ia-generativa/05-texto.html); aquí solo se usa lo que importa para leer comentarios. A diferencia de las reglas de palabras, **entiende el contexto**: sabe que «no está nada mal» es un elogio y que «la bolsa se rompió en el carrito» es de empaque sin que nadie escriba esa regla. Sirve para tres trabajos:

1. **Clasificar.** Se le da el libro de códigos en la instrucción y se le pide una etiqueta por comentario, con la **evidencia** (la frase del comentario que lo justifica) y un nivel de confianza.
2. **Resumir.** Dado un grupo de comentarios del mismo tema, redactar qué dicen, con un ejemplo textual.
3. **Proponer temas.** Dado un lote sin etiquetar, sugerir qué temas hay, para que una persona los revise y pase los buenos al libro de códigos.

Una instrucción de clasificación, en una versión corta, se ve así (los nombres son los del curso):

```
Eres un analista de una empresa de alimentos.
Clasifica cada comentario en UNO de estos temas, y solo estos:
empaque, sabor y calidad, precio, entrega en línea, disponibilidad en tienda, otros.
Definiciones: [las del libro de códigos, con lo que incluye y no incluye].
Responde en una línea por comentario: número, tema, frase del comentario que lo justifica.
Si no puedes decidir entre dos temas, responde «dudoso».
```

Tres detalles de la instrucción pesan más que el tamaño del modelo: **cerrar la lista** de temas (para que no invente etiquetas), **pedir la frase de evidencia** (para que una persona pueda comprobar rápido) y **permitirle decir «dudoso»** (para que no adivine). El orden de los comentarios, el modelo y la versión también cambian el resultado: por eso se guarda la instrucción, el nombre y la versión del modelo y la fecha, igual que un libro de códigos con versión.

Con qué se hace hoy: en un asistente de chat para lotes pequeños (decenas de comentarios, con datos que no sean de clientes reales), o por la interfaz de programación (*API*, *Application Programming Interface*) de un proveedor de modelos para miles, desde una hoja de cálculo o un programa; muchas plataformas de experiencia y de atención ya traen la clasificación de comentarios con modelos de lenguaje integrada. Lo que nunca cambia es la validación de las dos secciones que siguen. El capítulo sobre [alucinaciones](https://aaramirez.github.io/ia-generativa/02-alucinaciones-y-verificar.html) de ese curso explica por qué hay que verificar.

## Los riesgos: etiquetas inventadas, resúmenes que omiten lo raro, sesgos del idioma y datos personales enviados a un servicio externo

Un modelo de lenguaje lee muy rápido y escribe muy seguro, y esa seguridad es el riesgo. Los cuatro problemas que se encuentran al usarlo para leer comentarios:

- **Etiquetas inventadas.** Pide seis temas y un día responde «Servicio postventa» o «Sostenibilidad», porque el comentario lo evocaba. Peor: a un comentario que no dice nada del cierre le pone una evidencia que parece una cita pero no está. Se evita con una lista cerrada, con una regla en el programa que rechaza cualquier etiqueta fuera de la lista y comprobando que la frase de evidencia **aparece de verdad** en el texto del comentario.
- **Resúmenes que omiten lo raro.** Al resumir tres mil comentarios, el modelo cuenta lo frecuente y deja fuera lo que aparece pocas veces, que a veces es lo más grave: dos comentarios sobre un cuerpo extraño en un envase pesan más que doscientos sobre el color de la etiqueta. Por eso lo grave se busca con **reglas aparte** («cuerpo extraño», «enfermé», «alergia») que mandan el comentario a calidad el mismo día, y no depende del resumen.
- **Sesgos del idioma y de la variante.** Los modelos aprenden de enormes cantidades de texto en las que no todos los idiomas, países y maneras de hablar pesan lo mismo. Pueden entender peor un regionalismo, una abreviatura, una lengua indígena mezclada o el español escrito con faltas, y acertar menos justo con los clientes menos representados. Se mide el acierto **por grupo** (por canal, región o variante), no solo en total.
- **Datos personales enviados fuera.** Un comentario de la línea de atención puede traer un nombre, un teléfono, una dirección o un número de cuenta. Mandarlo a un servicio externo es una **decisión de datos**, no solo técnica: hay que anonimizar antes, o usar un servicio contratado con reglas claras, o no hacerlo. Las reglas están en [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) y las decisiones de la empresa, en el [capítulo 14](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html), a cargo de **Gabriela Ferreyra**, la jefa de datos. En las prácticas de este curso nunca se usan datos de clientes reales ni de la empresa.

A esto se suma un riesgo menos visible: **la variación**. Dos corridas del mismo modelo con la misma instrucción pueden dar etiquetas distintas en los casos de frontera, y una nueva versión del modelo puede cambiar los conteos de un trimestre a otro sin que los comentarios hayan cambiado. Por eso no se comparan conteos hechos con versiones distintas sin volver a validar.

## Validación humana: una muestra etiquetada a mano, métricas de acierto y revisión de los casos dudosos

La regla que cierra el capítulo: **no se cree en una clasificación automática hasta medirla**. La forma de medirla es la que ya se conoce: una **muestra** de comentarios etiquetada a mano, por personas que no vieron la etiqueta de la máquina, y la comparación de ambas.

*Diagrama: **Clasificar con un modelo y validar con personas.** Un flujo de seis pasos. Entran los comentarios, que primero pasan por un filtro de datos personales. El modelo, con el libro de códigos, devuelve tema, frase de evidencia y confianza. Un chequeo automático rechaza etiquetas fuera de la lista y evidencias que no estén en el texto. Los casos dudosos o con reglas de gravedad se desvían a una persona. De los demás se saca una muestra para que dos personas etiqueten a mano y se calcule el acierto con su margen. Si el acierto es suficiente se usa el conteo; si no, se corrige la instrucción o el libro y se repite.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-5))

Alimentos Ejemplo sacó una muestra al azar de **200 comentarios** de los 3.600. Dos personas de calidad y de mercadeo los etiquetaron a mano, discutieron los desacuerdos y dejaron una etiqueta de referencia. El modelo coincidió en **172: 86 %**. Con una muestra de 200 en una población de 3.600, ese 86 % tiene un **margen de unos ±4,7 puntos** (al 95 %): el acierto verdadero de todo el trimestre está, con esa confianza, entre 81 % y 91 %. La cuenta es la misma del [capítulo de tamaño de la muestra](https://aaramirez.github.io/analitica-de-negocio/08-tamano-de-la-muestra.html) de analítica y del margen de error del [capítulo 2](https://aaramirez.github.io/voz-del-cliente/02-encuestas.html): el margen baja con la raíz del tamaño de la muestra. Con 100 comentarios revisados sería ±6,7; con 400, ±3,2; para ±3 puntos hacen falta unos 450.

Cuatro medidas dicen más que el acierto total. Se leen de una **matriz de confusión** (*confusion matrix*), la tabla de qué etiquetó la máquina contra qué decidieron las personas:

- **Exactitud** (*accuracy*): del total, cuántos acertó. Es la que se usa arriba.
- **Precisión** (*precision*) de un tema: de lo que la máquina llamó «empaque», cuánto era de verdad empaque. Si es baja, el conteo infla el tema.
- **Exhaustividad** (*recall*) de un tema: de lo que era empaque, cuánto encontró la máquina. Si es baja, el conteo lo subestima.
- **Por tema y por grupo**, no solo en total. Un 86 % general puede esconder un 60 % en el tema que más importa.

Un ejemplo ilustrativo con el tema «Empaque» en la muestra de 200: la máquina lo marcó en 44 comentarios y 38 eran de verdad empaque (precisión de 38 ÷ 44 = 86 %); las personas encontraron 40 de empaque y la máquina halló 38 (exhaustividad de 38 ÷ 40 = 95 %). La máquina encuentra casi todo el empaque (95 %), pero marca de más: el conteo sale un poco inflado (44 contra 40). Para más sobre las dos medidas, ver [Wikipedia, precisión y exhaustividad](https://es.wikipedia.org/wiki/Precisi%C3%B3n_y_exhaustividad).

Hay una trampa de la muestra al azar: un tema pequeño casi no aparece. Si de los 3.600 comentarios solo **300** hablan del cierre de las galletas (el 8 %), en una muestra de 200 caerán unos **17**: con tan pocos, el acierto de ese tema tiene un margen de ±16 puntos y no se puede decir nada. Cuando importa un tema raro, se saca una muestra **dirigida**: se revisan, por ejemplo, 100 comentarios del tema, o 50 de cada tema. El laboratorio de abajo permite probarlo.

Por último, los **casos dudosos**: los que el modelo marca «dudoso», los que tienen confianza baja y los de reglas de gravedad se revisan **todos** por una persona; son pocos y son donde está el riesgo. Lo demás se deja a la máquina con la muestra de control, y se repite cada trimestre o cada vez que cambie el modelo, la instrucción o el tipo de comentario.

> **Laboratorio interactivo: Cuánta muestra revisar**
>
> Elige cuántos comentarios revisa una persona y cuál es el acierto real del clasificador (que en la vida real no se conoce, y aquí puedes fijar para aprender). Mira el margen con que esa muestra permite hablar del acierto de los 3.600 comentarios, saca una muestra simulada y compara lo que observaste con la verdad. Cambia el grupo a «solo empaque» o «solo el cierre de las galletas» y mira lo que pasa con los temas pequeños, y prueba revisar los comentarios de ese grupo en lugar de al azar.
>
> Se usa en la página: https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-lab-3

## Del tema al número: contar, seguir en el tiempo y cruzar con la nota, el cliente y el producto

Con los 3.600 comentarios etiquetados y validados (acierto del 86 %, con el margen de arriba), Tomás pasa por fin a lo que Andrea preguntó:

| Tema | Comentarios | % del total |
|---|---|---|
| Sabor y calidad | 900 | 25 % |
| Empaque | 720 | 20 % |
| Precio | 540 | 15 % |
| Entrega en línea | 504 | 14 % |
| Otros | 504 | 14 % |
| Disponibilidad en tienda | 432 | 12 % |
| **Total** | **3.600** | **100 %** |

Un conteo de un trimestre dice qué pasó; lo que ayuda a decidir es la **tendencia**. Al partir por mes, el empaque crece, y el cierre de las galletas, más rápido:

| Mes de 2026 | Comentarios del mes | Empaque | % empaque | Cierre del paquete de Galletas de avena | % del mes |
|---|---|---|---|---|---|
| Julio | 1.050 | 180 | 17,1 % | 54 | 5,1 % |
| Agosto | 1.200 | 230 | 19,2 % | 96 | 8,0 % |
| Septiembre | 1.350 | 310 | 23,0 % | 150 | 11,1 % |
| **Trimestre** | **3.600** | **720** | **20,0 %** | **300** | **8,3 %** |

*Diagrama: **El tema que crece.** Barras agrupadas por mes (julio, agosto y septiembre de 2026) con la parte de los comentarios que habla de empaque (17,1 %, 19,2 % y 23,0 %) y, dentro de ella, la del cierre del paquete de las Galletas de avena (5,1 %, 8,0 % y 11,1 %). Una nota marca junio de 2026, cuando se cambió el proveedor del cierre. Al pie, una lectura con cuidado: el número de comentarios también crece (de 1.050 a 1.350), así que se mira el porcentaje del mes y no la cantidad.* ([ver el diagrama](https://aaramirez.github.io/voz-del-cliente/12-texto-e-ia.html#12-diagrama-6))

Fíjate en dos cosas. Primero, se compara el **porcentaje del mes** y no la cantidad, porque el volumen total también crece (el mismo cuidado de los reclamos por millón del capítulo 11). Segundo, el cierre del paquete pasó del 5,1 % de los comentarios al 11,1 %: **más del doble en tres meses**. Es una señal fuerte, pero no es todavía una causa: el cambio de proveedor del cierre de junio de 2026 es una hipótesis para investigar con las herramientas del capítulo 11 (los cinco porqués, la espina de pescado), no una conclusión.

Los temas se **cruzan** con otras columnas para saber más:

- **Con el producto**: los 300 comentarios del cierre son del producto P01, Galletas de avena; ese dato sale de la columna «producto» (o de un tema más fino, «cierre»).
- **Con la nota**: si el comentario viene de una reseña con estrellas, el tema se cruza con la calificación y se ve qué temas hunden la nota. Con cifras ilustrativas de este capítulo, las reseñas que hablan del cierre promedian 2,1 estrellas y las de sabor, 3,9: el cierre es una queja que pesa.
- **Con el cliente**: cuando el comentario trae un correo o un identificador y hay permiso para unirlo, se pega a la ficha del cliente (es la vista 360 de un CRM, *Customer Relationship Management*, gestión de la relación con el cliente, que se ve en [«CRM»](https://aaramirez.github.io/sistemas-crm/09-servicio-al-cliente.html); el [capítulo 14](https://aaramirez.github.io/voz-del-cliente/14-plataformas-y-datos.html) trata el permiso). Se puede ver si quienes se quejan del cierre compran después menos, que enlaza con el [capítulo 6](https://aaramirez.github.io/voz-del-cliente/06-retencion-y-dinero.html).
- **Con el canal y la región**, para ver si el problema es de todos los compradores o de un grupo.

El resultado de este trabajo, una lista de temas con su tendencia, es la entrada del ciclo externo del [capítulo 13](https://aaramirez.github.io/voz-del-cliente/13-cerrar-el-ciclo.html): de los 4.800 comentarios del trimestre (los 1.200 reclamos y los 3.600 de consumidores) se obtienen los 12 problemas recurrentes, y de ellos el cambio «cierre del paquete de galletas», aprobado en el trimestre.

> **En la práctica.** Cuando Tomás le muestra a Andrea la tabla por mes, ella pregunta: «¿Y si el modelo se equivoca justo con el cierre?». Es la pregunta correcta. Tomás saca 100 comentarios etiquetados como «cierre del paquete», los revisan dos personas y confirman que 91 son de cierre y 9 son de otra cosa, por ejemplo, un paquete que llegó roto en el transporte: precisión del 91 %, con un margen de unos ±5 puntos por ser una muestra de 100 dirigida a ese tema. Con esa comprobación, el número se presenta en el comité con su margen y su método, no como un dato sin origen.

La idea clave: **La IA lee más rápido, no mejor: se le encarga clasificar, se le pide que muestre su evidencia y una persona comprueba una muestra antes de creerle.**

### Pruébate

- **¿Para qué sirve el «qué no incluye» de cada código del libro de códigos?**
  Respuesta: Para decidir los casos de frontera. Dice a qué otro código va un comentario que parece de dos temas y evita que cada persona (o la máquina) decida a su manera.
- **Andrea y Tomás coinciden en el 90 % de los comentarios. ¿Por qué eso no basta para decir que codifican bien?**
  Respuesta: Porque por azar ya coincidirían bastante, sobre todo si un tema es muy frecuente. El kappa quita el acuerdo por azar: en el ejemplo, 90 % de acuerdo da un kappa de 0,78.
- **¿Por qué un lector de sentimiento basado en diccionario falla con «Qué rapidez: solo dos semanas para recibir mi pedido»?**
  Respuesta: Porque suma las palabras y «rapidez» pesa como positiva; no capta la ironía, que está en lo que la frase quiere decir y no en sus palabras.
- **Un modelo de lenguaje responde con el tema «Sostenibilidad», que no está en el libro de códigos. ¿Qué pasó y cómo se evita?**
  Respuesta: Inventó una etiqueta. Se evita cerrando la lista en la instrucción, rechazando automáticamente lo que no esté en ella y pidiendo la frase de evidencia para comprobarla.
- **Una muestra de 200 comentarios da 86 % de acierto. ¿Qué se puede decir del acierto de los 3.600?**
  Respuesta: Que con 95 % de confianza está entre 81 % y 91 % (±4,7 puntos). Un solo número sin margen daría una falsa precisión.
- **¿Por qué una muestra al azar de 200 no sirve para medir el acierto en el tema «cierre del paquete»?**
  Respuesta: Porque de los 3.600 comentarios solo 300 son de ese tema, y en la muestra caerían unos 17: con tan pocos el margen pasa de ±16 puntos. Para un tema pequeño se revisa una muestra dirigida a ese tema.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los **embeddings** (representaciones numéricas de texto) y cómo ayudan a agrupar comentarios parecidos aunque usen palabras distintas?
   Pista: busca «text embeddings explicación» y «semantic search».
2. ¿Qué es el **kappa ponderado** (*weighted kappa*) y cuándo conviene usarlo en lugar del kappa simple?
   Pista: busca «weighted kappa ordinal categories».
3. ¿Qué es un **clasificador de cero ejemplos** (*zero-shot*) y uno de **pocos ejemplos** (*few-shot*), y cómo se aplican a un libro de códigos?
   Pista: busca «zero-shot few-shot classification prompt».
4. ¿Qué es el **análisis de sentimiento por aspecto** (*aspect-based sentiment analysis*) y qué problema del comentario mixto resuelve?
   Pista: busca «aspect-based sentiment analysis».
5. ¿Qué hacen la **lematización** y el **stemming** antes de contar palabras en español?
   Pista: busca «lematización stemming español procesamiento de lenguaje natural».

### Para saber más

- [Wikipedia: análisis de contenido (en inglés)](https://en.wikipedia.org/wiki/Content_analysis) · lectura
- [Wikipedia: coeficiente kappa de Cohen](https://es.wikipedia.org/wiki/Coeficiente_kappa_de_Cohen) · lectura
- [Wikipedia: análisis de sentimiento](https://es.wikipedia.org/wiki/An%C3%A1lisis_de_sentimiento) · lectura
- [scikit-learn: extracción de características de texto (en inglés)](https://scikit-learn.org/stable/modules/feature_extraction.html) · referencia
- [Wikipedia: matriz de confusión](https://es.wikipedia.org/wiki/Matriz_de_confusi%C3%B3n) · lectura
