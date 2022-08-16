<div align="center">
<br>
<img alt="J.HRAS" src="https://github.com/juanrodace/J.HRAS/blob/main/.icons/0_HRAS.png" width="250px">
<br><b><h1>Modelación hidráulica a superficie libre con HEC-RAS</h1></b><br></div>

La modelación hidráulica consiste en del desarrollo de un modelo que pretende reproducir determinados fenómenos, estados o procesos relacionados con el flujo del agua. Los resultados obtenidos tras los análisis realizados con estos modelos se emplean en el ámbito de la ingeniería civil para tratar diferentes aspectos, como pueden ser los relacionados con la transporte y distribución del agua, intervención de cauces, desarrollo de estructuras o vías, hidráulica fluvial entre otros. Este tipo de estudios se han llevado a cabo a lo largo de la ingeniería en un principio con modelos matemáticos manuales, ahora se han venido desarrollando y mejorando diferentes herramientas computacionales que simulan el comportamiento de dichas corrientes para disminuir el tiempo de ejecución de estas labores y también para mejorar la calidad de los cálculos y así tomar mejores decisiones. HEC-RAS es quizás una de las herramientas más aprobadas y utilizadas desde el punto de vista práctico, ya que además de contar con modelos 1D/2D, tiene la ventaja de ser un software de libre acceso, volviéndolo muy accesible por los diferentes usuarios a través de todo el mundo.

La Escuela Colombiana de Ingeniería ofrece este curso-virtual de educación continuada por medio del cual se ofrece la formación necesaria para realizar estos modelos de canales artificiales y/o cauces naturales empleando el programa de HEC-RAS desarrollado por el Centro de Ingeniería Hidrológica (HEC) del US Army Corps of Engineers (USACE). Este software permite realizar modelos de flujo a superficie libre en condición permanente y no permanente, unidimensional y bidimensional, inclusión de obras hidráulicas, gestión del riesgo, determinación de áreas de inundación, modelos con transporte de sedimentos y socavación y modelado de calidad.

## Objetivo

Es este curso aprenderá a conocimientos mínimos acerca de la modelación hidráulica y aquellos necesarios para el manejo del software de simulación hidráulica HEC-RAS tanto unidimensional como bidimensional en condición de flujo permanente y no permanente, de forma que sea capaz de aplicarlo en la resolución de casos prácticos relacionados con la ingeniería fluvial y de canales abiertos a nivel local, regional y global.

## Dirigido a

Entidades públicas, empresas prestadoras de servicios, autoridades ambientales, privados, profesionales y/o estudiantes en Ingeniería Civil, Ingeniería Sanitaria y Ambiental, personal que labore áreas de consultoría en la Gestión del Riesgo, en el sector de agua y obras hidráulicas y el modelamiento de inundaciones como herramienta de planificación para el ordenamiento del territorio.

## Metodología

El curso virtual tendrá un enfoque teórico-práctico. La parte teórica comprende videos y presentaciones de forma tal que se abarcan con rigor y reflexión los conceptos básicos y fundamentales sobre HEC-RAS; y como parte del componente práctico, se desarrollarán ejemplos de modelación y ejecuciones del modelo.

* Se revisan los procesos de métodos básicos de creación de modelos hidráulicos, incluyendo en cada tema ejercicios resueltos paso a paso. Tanto los fundamentos como las prácticas con HEC-RAS están explicados en documentos de texto, presentaciones, y videotutoriales, planificados con una complejidad progresiva. 
* El material multimedia está disponible en un repositorio GitHub con videos asociados a la plataforma Stream de Microsoft Office 365, al que cada alumno puede acceder libremente.
* El aprendizaje es remoto, y por lo tanto resulta compatible con su actividad diaria: el alumno hace el curso a su ritmo, siguiendo su mejor horario. 
* Se planifica el temario a lo largo de 8 semanas, incluyendo unas tareas con HEC-RAS para evaluar el aprovechamiento de este. Las consultas pueden formularse vía correo electrónico o mensaje en plataforma de Microsoft Teams y serán respondidas. El alumno podrá ver vídeos de cómo se resuelven las prácticas, y dispondrá de las tareas resueltas al final del curso. 

## Requisitos académicos

* Ser estudiante o profesional en ingeniería civil, ambiental, sanitario o carreras afines.
* Nociones básicas en propiedades de los fluidos y su transporte.
* Nociones básicas en sistemas de información geográfica (SIG).

## Requisitos técnicos

* Computador con Microsoft® Windows 98/NT/2000/XP/Vista/7/8/8.1/10, audio y video.
* Contar con conexión a internet.
* Software de modelación hidráulica HEC-RAS v.6.2.
* Software QGIS v.3.10.1 o similar.

## Contenido
### Sección 1. Introducción y fundamentos generales

|Microconteido| Detalle|
|---------------------------|-------------------|
| [Conceptos básicos de flujo a superficie libre.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/FundamentalConcepts) |
En esta clase se presentan los conceptos generales requeridos para entender el flujo a superficie libre, en diferentes condiciones, considerando sus características geométricas, cinéticas y dinámicas. Dentro de esta clase revisaremos los siguientes temas: Flujo a superficie libre, distribución de velocidades, elementos geométricos de la sección de un canal, clasificación del flujo, conservación de la energía en flujo permanente, conservación del momentum en flujo permanente y profundidad crítica.|
| [Flujo uniforme y variado.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/VariedFlow) |En esta clase se revisan los conceptos generales del flujo uniforme, gradualmente variado y rápidamente variado en un sistema de flujo a superficie libre en condiciones permanentes.|
| [Flujo no permanente](https://github.com/juanrodace/J.HRAS/blob/main/Section01/UnstadyFlow) |En esta clase se estudian los conceptos básicos y ecuaciones del flujo no permanente en sistemas hidráulicos a superficie libre.|
| [Estudio hidráulico.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/HydraulicSystems) | En esta clase se presentan los conceptos básicos requeridos para realizar los estudios requeridos asociados a la intervención de un cuerpo de agua superficial para atender un problema o necesidad de manejo, intervención, evaluación, aprovechamiento o similares. Este tipo de intervenciones requieren una serie de procedimientos y estudios que por lo general deben ser aprobados por las autoridades ambientales competentes. Se tratarán temas relacionados con análisis de frecuencias de caudales, obtención de caudales, análisis de batimetrías, modelamiento hidráulico para flujos estacionarios y no estacionarios, transporte de sedimentos, definición de planicies de inundación y análisis de obras hidráulicas típicas.| 
|[Modelación hidráulica.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/HydraulicModeling) | En esta sección se presentan los conceptos relacionados a la definición de condiciones de frontera para la modelación hidráulica, así como los conceptos de calibración de un modelo que competen la determinación de características físicas y operacionales de un sistema existente, que ingresados como datos al modelo computacional permitan obtener resultados realistas.|
| [Estructuras hidráulico.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/HydraulicStructures) | | 
|[HEC-RAS. Generalidades, usos y estructura.](https://github.com/juanrodace/J.HRAS/blob/main/Section01/HECRAS) | En esta clase se presentan las generalidades del software de modelización hidráulica desarrollado por el Hydrologic Engineering Center, el cual es uno de los programas de referencia dentro de su campo. Así mismo, su obtención, descarga, instalación, características básicas, uso generalizado, actualización y estructura.|

### Sección 2. Modelación hidráulica básica

|Microconteido| 
|---------------------------|
|Cargue y   validación geométrica básica.|
|Cargue de   información topográfica.|
|Modificación de la geoetría.|
|Definición de   condiciones hidráulicas y de frontera.|
|Simulación en   régimen permanente 1D.|
|Simulación en   régimen no permanente 1D.|
|Visualización   de resultados.|
|Errores y   avisos comunes.|

### Sección 3. Modelación con opciones avanzadas

|Microconteido|
|---------------------------|
|Definición de coeficiente Manning a partir de coberturas.|
|Tramos con confluencias.|
|Incorporación de estructuras hidráulicas.|
|Uso de diques en la modelación.|
|Cálculo de la socavación general y local.|


### Sección 4. Modelación de flujo bidimensional

|Microconteido|
|---------------------------|
|Herramienta RAS Mapper.|
|Procesamiento del MDT.|
|Cargue de la geometría y definición de la malla.|
|Condiciones hidráulicas iniciales y de frontera.|
|Simulaciones de flujo bidimensional.|
|Visualización y generación de mapas de inundación.|
|Obras hidráulicas en modelaciones bidimensionales.|
