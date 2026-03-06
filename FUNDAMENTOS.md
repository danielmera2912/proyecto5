# Fundamentos Teóricos: Los Sistemas Inteligentes

## ¿Qué es un sistema inteligente?

La RAE define los sistemas inteligentes como aquellos controlados por computadora que son capaces de responder a cambios del entorno para establecer las condiciones óptimas de funcionamiento **sin intervención humana**.

Wikipedia lo define de forma más técnica: un sistema inteligente es un programa de computación que reúne características y comportamientos asimilables a los de la inteligencia humana o animal. Para que sea completo, debe incluir sentidos para recibir información del entorno, capacidad de actuar, memoria para archivar sus experiencias y, lo más importante, capacidad de aprender de esa experiencia para mejorar su rendimiento.

> Fuente: [Wikipedia — Sistema inteligente](https://es.wikipedia.org/wiki/Sistema_inteligente)

---

## Las siete cuestiones fundacionales de la IA

En 1955, John McCarthy, Marvin Minsky, Claude Shannon y Herbert Simon prepararon la Conferencia de Dartmouth partiendo de la idea de que todos los aspectos del aprendizaje humano pueden describirse con suficiente precisión como para que una máquina los simule. Para llegar ahí, identificaron siete grandes preguntas que todavía hoy siguen siendo relevantes:

**1. Capacidad computacional**
> *"La velocidad y memoria de los ordenadores actuales podría ser insuficiente para simular muchas de las funciones superiores del cerebro humano, pero el principal obstáculo no es la falta de capacidad de las máquinas, sino nuestra incapacidad para programar (...)"*

Básicamente decían que el problema no era el hardware sino que no sabíamos cómo traducir la inteligencia a instrucciones que una máquina pudiera ejecutar.

**2. Lenguaje**
Los humanos pensamos en gran parte con palabras. ¿Se puede programar un ordenador para que use el lenguaje igual que nosotros, integrando términos nuevos en frases con significado?

**3. Capacidad de abstracción en las redes neuronales**
¿Cómo se organiza una red de neuronas para que llegue a formar conceptos? Esta pregunta anticipaba lo que décadas después serían las redes neuronales profundas.

**4. Eficiencia**
¿Es eficiente resolver un problema de esta manera? Necesitaban un criterio para decidir si abordar un problema con un determinado método o buscar otra estrategia. Hoy esto se estudia como complejidad computacional.

**5. Superarse a uno mismo**
> *"Probablemente una máquina verdaderamente inteligente llevará a cabo tareas que pueden ser descritas como de superación personal."*

Es lo que hoy reconocemos en el aprendizaje por refuerzo: sistemas que mejoran solos con la experiencia.

**6. Pensamiento abstracto**
> *"Puede valer la pena hacer un intento de clasificar las abstracciones, y describir métodos por los que las máquinas podrían generar abstracciones a partir de estímulos sensoriales y otros datos."*

La capacidad de extraer ideas generales a partir de ejemplos concretos, que es justo lo que hacen los modelos de deep learning.

**7. Aleatoriedad y creatividad**
> *"Una conjetura atractiva, y sin embargo claramente incompleta, es que la diferencia entre el pensamiento creativo y el pensamiento competente poco imaginativo reside en la introducción de una cierta aleatoriedad."*

Sorprendentemente actual: los modelos generativos de hoy (Stable Diffusion, GPT) usan muestreo estocástico exactamente por esto.

> Fuente: [ELLIS Alicante — Historia de la Inteligencia Artificial](https://ellisalicante.org/book/historia-de-la-inteligencia-artificial/)

---

## Las 8 capacidades requeridas de un sistema inteligente

Según Wikipedia, para que un sistema inteligente pueda considerarse completo tiene que incluir estas funcionalidades:

**Inteligencia** — Hay muchas definiciones, pero la más práctica es: la inteligencia es el nivel del sistema en lograr sus objetivos. Cuanto mejor los logra, más inteligente es.

**Sistematización** — El sistema es una parte del universo con extensión limitada en espacio y tiempo. Sus componentes tienen más correlación entre sí que con el exterior, formando un todo organizado.

**Objetivo** — Sin un objetivo definido no hay sistema inteligente. Puede haber un objetivo principal y varios subobjetivos.

**Capacidad sensorial** — El sistema necesita sentidos para recibir información del entorno y poder actuar de forma interactiva. Sin percepción, no hay interacción posible con el mundo.

**Conceptualización** — Un concepto es el elemento básico del pensamiento: el almacenamiento físico de información (en neuronas o electrones). La capacidad de conceptualizar supone desarrollar niveles de abstracción a partir de esa información.

**Reglas de actuación** — Son el resultado de la experiencia o de interpretar la propia memoria. Relacionan una situación con las consecuencias de actuar de cierta manera.

**Memoria** — Almacenaje físico de conceptos y reglas de actuación. Es lo que guarda la experiencia del sistema.

**Aprendizaje** — Probablemente la capacidad más importante. El sistema aprende conceptos a partir de los sentidos y reglas de actuación a partir de la experiencia. Una regla aumenta en valor si permitió lograr un objetivo. También incluye detectar patrones entre situaciones y situaciones futuras.

> Fuente: [Wikipedia — Sistema inteligente](https://es.wikipedia.org/wiki/Sistema_inteligente)

---

## Los 5 principios éticos de la IA

Según el artículo de Paradigma Digital en Computing, estos son los principios fundamentales que deben guiar el desarrollo de sistemas de IA:

**1. IA justa y libre de prejuicios** — Los sistemas deben evitar discriminar a personas o grupos. Para eso hay que asegurarse de no usar datos de entrenamiento sesgados y controlar la discriminación algorítmica.

**2. Cumplir y ayudar a cumplir** — Hay que identificar claramente quién es responsable de las decisiones que toma un sistema autónomo y garantizar que el desarrollo cumpla con la legislación vigente. También hay que evaluar las consecuencias negativas y positivas antes de implantarlo.

**3. Transparencia y explicabilidad** — Los algoritmos deben ser trazables y auditables en todas sus etapas: desde la captura de datos hasta la toma de decisiones. Cualquier intervención del sistema debe poder explicarse de forma satisfactoria.

**4. Seguridad y privacidad** — Los sistemas no deben comprometer la privacidad de nadie. Deben cumplir el GDPR, proteger los datos y garantizar los derechos de las personas. Además, y esto me parece muy importante, ninguna persona debe ser objeto de una decisión tomada únicamente por un sistema automatizado sin supervisión humana suficiente.

**5. Orientación al impacto positivo** — La IA debe beneficiar al mundo en general, no solo a quien la desarrolla o usa. Los sistemas autónomos deben estar alineados con valores humanos: dignidad, derechos y diversidad cultural.

Desde 2026 también está en vigor la **Ley Europea de IA (AIA)**, que prohíbe usos de alto riesgo como la manipulación social o la vigilancia masiva, y obliga a los sistemas a ser transparentes y explicables.

> Fuente: [Computing — La ética de la IA: 5 principios fundamentales](https://www.computing.es/analytics/la-etica-de-la-ia-5-principios-fundamentales/)
