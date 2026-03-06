# Análisis de tres aplicaciones de IA

He buscado tres aplicaciones actuales de la IA en campos distintos y he analizado cuáles de las ocho capacidades requeridas (según Wikipedia) cumple cada una y cuáles no. Las capacidades que evalúo son:

| Código | Capacidad |
|---|---|
| C1 | Inteligencia |
| C2 | Sistematización |
| C3 | Objetivo |
| C4 | Capacidad sensorial |
| C5 | Conceptualización |
| C6 | Reglas de actuación |
| C7 | Memoria |
| C8 | Aprendizaje |

---

## Aplicación 1: Diagnóstico médico por imagen

**Campo: Medicina y salud**

Los sistemas de IA para diagnóstico médico analizan imágenes médicas (radiografías, retinografías, tomografías...) y detectan patologías. Algunos ejemplos que he encontrado: Google DeepMind desarrolló un sistema para detectar retinopatía diabética a partir de imágenes de fondo de ojo con una sensibilidad del 97,5%; Aidoc es un sistema aprobado por la FDA que detecta hemorragias y embolias en tomografías en tiempo real; y PathAI ayuda a patólogos a analizar muestras de tejido en oncología.

**¿Cómo funciona?**

A grandes rasgos, se entrena una red neuronal convolucional con miles o millones de imágenes médicas etiquetadas por expertos. La red aprende a extraer patrones jerárquicos: primero bordes, después texturas, después formas, y al final aprende a asociar esos patrones con diagnósticos concretos. Cuando le llega una imagen nueva, genera una probabilidad para cada posible diagnóstico y puede incluso marcar las zonas de la imagen que han influido en su decisión (esto se llama Grad-CAM).

**Análisis de las 8 capacidades:**

| Capacidad | ¿Se cumple? | Justificación |
|---|---|---|
| C1 – Inteligencia | Sí | Logra su objetivo (detectar patologías) con alta precisión, en muchos casos superando a especialistas humanos. |
| C2 – Sistematización | Sí | Sus componentes están claramente interrelacionados: entrada de imagen → preprocesamiento → modelo → resultado. Es un sistema organizado como un todo. |
| C3 – Objetivo | Sí | El objetivo está claro: detectar si hay una patología en la imagen. Puede tener subobjetivos como localizar la zona afectada o clasificar la gravedad. |
| C4 – Capacidad sensorial | Sí | Su "sentido" son las imágenes médicas digitales. A través de ellas percibe la información que necesita. |
| C5 – Conceptualización | Parcialmente | Las capas de la red forman representaciones abstractas internas (algo parecido a conceptos como "tumor" o "hemorragia"), pero no son conceptos explícitos como los que maneja un médico. Son números en una red. |
| C6 – Reglas de actuación | Parcialmente | El sistema aprende reglas implícitas del tipo "si aparece este patrón, entonces probablemente sea esta patología", pero están codificadas en los pesos y no son interpretables fácilmente. Además no actúa más allá de dar un diagnóstico. |
| C7 – Memoria | Sí | Los pesos de la red son su memoria: almacenan todo lo aprendido durante el entrenamiento, es decir, los patrones de millones de imágenes. |
| C8 – Aprendizaje | Sí | Es la base de cómo funciona. Aprende de imágenes etiquetadas, detecta patrones entre imagen y diagnóstico, y puede mejorar con nuevos datos mediante fine-tuning. |

Lo que más me llama la atención de esta aplicación es que falla en las capacidades más "cognitivas" (conceptualización y reglas explícitas) pero es muy buena en aprendizaje y percepción. No planifica ni razona como un médico, pero reconoce patrones mejor que él.

---

## Aplicación 2: Vehículos autónomos

**Campo: Transporte**

Los coches autónomos son capaces de conducir sin que haya nadie al volante. Los ejemplos más conocidos son Waymo (de Alphabet/Google), que ya opera robotaxis comerciales en varias ciudades de EE.UU. con nivel 4 de autonomía, y Tesla con su sistema FSD, que funciona en nivel 2-3 y requiere que el conductor esté atento.

**¿Cómo funciona?**

Un vehículo autónomo combina varios sensores a la vez: LiDAR para crear un mapa 3D del entorno, cámaras para detectar señales y semáforos, radar para medir velocidad de objetos y ultrasonidos para maniobras de aparcamiento. Con todos esos datos, el sistema identifica los objetos del entorno (peatones, coches, señales), predice qué van a hacer y planifica qué debe hacer él: qué ruta seguir, cuándo frenar, cuándo adelantar. Por último, eso se traduce en movimientos reales del volante, freno y acelerador. Este ciclo completo ocurre entre 10 y 20 veces por segundo.

**Análisis de las 8 capacidades:**

| Capacidad | ¿Se cumple? | Justificación |
|---|---|---|
| C1 – Inteligencia | Sí | Logra conducir de forma segura. Waymo tiene una tasa de accidentes menor que la media de conductores humanos en las mismas zonas. |
| C2 – Sistematización | Sí | Es un sistema muy bien organizado: cada módulo (sensores, percepción, predicción, planificación, control) depende del anterior y alimenta al siguiente de forma continua. |
| C3 – Objetivo | Sí | Objetivo principal: llevar al pasajero al destino de forma segura. Subobjetivos: respetar las normas, mantener distancia de seguridad, minimizar tiempo de viaje... |
| C4 – Capacidad sensorial | Sí | Tiene múltiples sentidos (LiDAR, cámaras, radar, ultrasonidos, GPS) y los combina para construir una representación completa del entorno en tiempo real. Es la capacidad más fuerte de este sistema. |
| C5 – Conceptualización | Sí | A partir de nubes de puntos y píxeles, el sistema forma conceptos como "peatón", "semáforo en rojo" o "zona de obras". Pasa de datos crudos a significado, que es exactamente lo que se pide en esta capacidad. |
| C6 – Reglas de actuación | Sí | Tiene reglas claras: ceder el paso a peatones en el paso de cebra, frenar si el semáforo está en rojo, apartarse si llega una ambulancia. Combina reglas programadas con otras aprendidas de la experiencia. |
| C7 – Memoria | Sí | Tiene varios tipos de memoria: los pesos de sus redes (experiencia de entrenamiento), mapas HD del entorno, y también un tracking de objetos de los últimos segundos para predecir trayectorias. |
| C8 – Aprendizaje | Sí | Se entrena con millones de kilómetros de datos reales y simulados. Tesla usa un sistema llamado shadow mode donde el coche predice lo que haría y lo compara con el conductor humano para mejorar. |

De las tres aplicaciones, esta es la que cumple todas las capacidades. Tiene sentido: es el sistema que más necesita parecerse a un humano completo para funcionar, porque tiene que percibir, razonar, recordar, aplicar reglas y adaptarse constantemente a un entorno imprevisible.

---

## Aplicación 3: IA generativa de imágenes

**Campo: Arte y creatividad**

Los modelos generativos crean imágenes originales a partir de texto. Los más conocidos son Stable Diffusion (de código abierto, es el que generó la imagen de portada del proyecto), DALL·E 3 de OpenAI, Midjourney y Sora (para vídeo).

**¿Cómo funciona?**

Estos sistemas usan modelos de difusión. Durante el entrenamiento, aprenden a "deshacer" el ruido: se cogen imágenes reales, se les añade ruido progresivamente hasta que son ruido puro, y la red aprende a invertir ese proceso. Para generar una imagen, se parte de ruido aleatorio y se va eliminando ruido paso a paso, guiado por el texto del usuario. El texto se convierte en un vector numérico (gracias a modelos como CLIP) que orienta en qué dirección eliminar el ruido. Todo esto suele ocurrir en un espacio comprimido (espacio latente) para que sea más rápido.

**Análisis de las 8 capacidades:**

| Capacidad | ¿Se cumple? | Justificación |
|---|---|---|
| C1 – Inteligencia | Sí | Logra su objetivo: generar imágenes coherentes con el texto. Los resultados actuales son a veces indistinguibles de fotografías reales o de arte humano. |
| C2 – Sistematización | Sí | El sistema tiene partes bien definidas e interrelacionadas: codificador de texto, proceso de difusión, decodificador de imagen. Funcionan como un todo. |
| C3 – Objetivo | Parcialmente | Tiene un objetivo técnico claro (generar una imagen coherente con el prompt), pero no tiene metas propias ni iniciativa. Si nadie le da un prompt, no hace nada. |
| C4 – Capacidad sensorial | Parcialmente | Recibe información en forma de texto e imágenes de referencia, pero no percibe el mundo físico. No tiene sensores. Su "percepción" está limitada a lo que le da el usuario. |
| C5 – Conceptualización | Sí | Ha aprendido conceptos complejos a partir de miles de millones de pares imagen-texto: sabe lo que es "un gato", "el estilo impresionista" o "una ciudad futurista" y puede combinarlos de formas originales. |
| C6 – Reglas de actuación | Parcialmente | Ha aprendido reglas implícitas como "si el prompt dice atardecer, usar tonos cálidos". Pero son estadísticas y no explícitas, y el sistema no "actúa" en un entorno real: solo genera una imagen. |
| C7 – Memoria | Sí | Los pesos del modelo guardan todo lo aprendido en el entrenamiento. Aunque no tiene memoria entre generaciones: cada imagen es independiente. |
| C8 – Aprendizaje | Sí | Se entrena con enormes cantidades de pares imagen-texto. Además puede hacer fine-tuning con pocas imágenes para aprender estilos específicos (LoRA, DreamBooth). |

Lo más interesante de esta aplicación es que la aleatoriedad, que es uno de los principios del pensamiento creativo según la cuestión 7 de Dartmouth, está literalmente en el centro de su funcionamiento: parte de ruido aleatorio para crear algo nuevo.

---

## Comparativa

| Capacidad | Diagnóstico médico | Vehículos autónomos | IA generativa |
|---|---|---|---|
| Inteligencia | Sí | Sí | Sí |
| Sistematización | Sí | Sí | Sí |
| Objetivo | Sí | Sí | Parcial |
| Capacidad sensorial | Sí | Sí | Parcial |
| Conceptualización | Parcial | Sí | Sí |
| Reglas de actuación | Parcial | Sí | Parcial |
| Memoria | Sí | Sí | Sí |
| Aprendizaje | Sí | Sí | Sí |

Las tres comparten las capacidades de inteligencia, sistematización, memoria y aprendizaje, lo que confirma que el machine learning es la base de la IA actual. La diferencia está en qué tan "completo" es el sistema: los vehículos autónomos necesitan todas las capacidades porque operan en el mundo real, mientras que el diagnóstico médico y la IA generativa están más especializados y les faltan algunas.

Éticament, las tres plantean problemas distintos. El diagnóstico médico tiene el problema del sesgo en los datos (si se entrenó con imágenes de cierto tipo de población, puede fallar con otras). Los vehículos autónomos tienen el problema de la responsabilidad (¿quién es culpable si hay un accidente?) y también el del impacto laboral en conductores profesionales. La IA generativa tiene el problema de los derechos de autor (se entrenó con imágenes de artistas sin pedirles permiso) y el de la desinformación. En todos los casos, los principios éticos de Paradigma Digital que he recogido en FUNDAMENTOS.md son aplicables.
