
# Proyecto final

## Introducción

En esta actividad se presenta la propuesta de diseño del proyecto que se está desarrollando.
En primer lugar, se aborda la problemática identificada, los componentes principales de la solución y la forma en que los usuarios interactúan con ella. Posteriormente, se detalla eldiseño del sistema para explicar su funcionamiento y mostrar su relación con los requerimientos funcionales y no funcionales establecidos en la actividad anterior. Asimismo, se identifican las principales actividades necesarias para construir el proyecto y cómo se distribuyen las tareas específicas entre los integrantes del equipo. Finalmente, se exponen las modificaciones realizadas a partir de las actividades 09 y 11, acompañadas de la justificación
correspondiente para cada cambio.

## Descripción de la problemática

Hoy en día, mucha gente no tiene organizados sus archivos personales. Por lo general, las personas no recuerdan en dónde los guardan, olvidan los nombres de sus carpetas y de sus archivos, e incluso se les olvida que existen los archivos que descargaron. Los documentos de trabajo, los archivos personales y las descargas terminan mezclados en un mismo equipo, sin
un criterio claro de clasificación, lo que hace cada vez más difícil localizar un archivo específico.

El problema principal es la falta de organización de los archivos personales, que hace que los
usuarios no recuerden la ubicación ni el nombre de sus carpetas y archivos, ni la existencia de
los archivos descargados. Esto representa una necesidad real porque quienes olvidan dónde
guardaron un archivo importante pierden tiempo buscándolo o, en el peor de los casos, no lo
vuelven a encontrar. Por eso se requiere una forma de mantener los archivos clasificados y de
encontrarlos con facilidad.

**Causas:**

- No se organizan los archivos desde que se crean o se descargan.
- Los archivos descargados se acumulan y se olvidan.
- Se olvidan los nombres de los archivos y de las carpetas donde se guardaron.
- No existe una separación clara entre archivos de trabajo, personales y descargados.
- Se acumulan archivos que ocupan demasiado espacio.

**Consecuencias:**

- Pérdida de tiempo al buscar un archivo manualmente.
- Dificultad para encontrar archivos importantes cuando se necesitan.
- Archivos olvidados que ocupan espacio de almacenamiento innecesariamente.
- Riesgo de perder información relevante de trabajo o personal.

Actualmente, los usuarios intentan recordar en qué carpeta guardar el archivo y lo buscan abriendo carpeta por carpeta o con el buscador del sistema operativo. Además, no se separan los archivos por categorías ni se identifican cuáles son los que más espacio ocupan. La organización, cuando se hace, es manual, lo que quita tiempo.

Una solución de software puede ayudar porque puede indexar los archivos, es decir, registrar su nombre, ubicación, tipo y tamaño, y organizarlos automáticamente por categorías: trabajo,
personales, descargados y los que ocupan demasiado espacio, etc. De esta forma, el usuario ya no depende de recordar dónde guardó cada cosa, puede encontrar sus archivos perdidos con mayor facilidad y evita que se le olviden los archivos descargados o pesados.

## Objetivo del proyecto
**Objetivo general:**

Desarrollar un programa que indexe y organice los archivos personales de los usuarios en categorías (trabajo, personales, descargados y archivos que ocupan demasiado espacio), para que puedan encontrar fácilmente los archivos y carpetas que se les hayan olvidado y no pierdan su información.

Se desarrollará un programa que revisa los archivos del equipo, los organiza por categorías y ayuda al usuario a encontrar los que se le han perdido o que ya no recordaba tener.

Está dirigido a personas de cualquier edad que guardan sus archivos personales en la computadora y que, por la cantidad que tienen, se les olvida dónde dejaron un archivo o
carpeta importante, cómo lo nombraron o incluso que lo habían descargado.

El problema que se resolverá es la falta de organización de los archivos personales, que hace que los usuarios no se acuerden de dónde están sus archivos ni de cómo se llaman sus
carpetas, y que se les olviden los archivos que descargaron.

Al terminar el proyecto esperamos tener un programa funcional que indexe y organice los archivos del usuario en las categorías de trabajo, personales, descargados y de gran tamaño, y que le permita buscarlos y encontrarlos fácilmente. Con esto, el usuario ya no tendría que preocuparse por olvidar dónde guardó sus cosas, y podría encontrar rápido los archivos que antes daba por perdidos.

## Identificación de usuarios y necesidades

Este programa se instala directamente en los archivos de la computadora de cada persona. Se espera que los usuarios de este programa sean de dos tipos: los usuarios generales y los
usuarios con archivos de trabajo o estudio, que son los usuarios principales.

**Usuarios generales:**

Es cualquier persona que almacena varios documentos en su computadora.

Actividades: indexar sus carpetas, buscar por categorías sus archivos, encontrar un archivo cuyo nombre o ubicación olvidó, y revisar sus descargas.

Necesidades: buscar rápidamente un archivo sin tener que abrir carpeta por carpeta, recordar los archivos descargados, saber cuáles ocupan más espacio, tener los archivos separados por categorías sin tener que hacerlo uno mismo.

**Usuario con archivos de trabajo o estudio (usuario principal):**

Es una persona que tiene muchos documentos de trabajo mezclados con archivos personales
y descargas.

Actividades: indicar qué carpetas son consideradas de trabajo, clasificar los archivos de las mismas, buscar documentos específicos y configurar el tamaño a partir del cual un archivo se considera pesado.

Necesidades: separar lo laboral de lo personal de forma clara, localizar los documentos importantes cuando los necesite y no perder información relevante de trabajo.

**Usuarios con derecho administrativo:**

El programa corre localmente en el equipo de cada uno, por lo que no hay un rol administrativo aparte. El usuario podrá configurar las carpetas a analizar, el tamaño máximo
y las reglas de clasificación.

## Requerimientos funcionales

**RF-01. Selección de carpetas a escanear:** El sistema le permitirá al usuario elegir una o varias carpetas de su equipo para su análisis. Resultado: se examinan únicamente los directorios seleccionados.

**RF-02. Archivos indexados:** El sistema buscará dentro de las carpetas elegidas, incluyendo las subcarpetas, y de cada archivo guardará su nombre, ubicación, tipo, tamaño y fecha de modificación. Resultado: un índice con todos los archivos que se han encontrado.

**RF-03. Clasificación automática por categoría:** El sistema asignará a cada archivo una de las categorías: trabajo, personales, descargados o gran tamaño, según la carpeta donde se encuentre, su tipo y su tamaño. Resultado: cada archivo indexado queda asociado a una categoría.

**RF-04. Buscar archivos:** El sistema permitirá buscar por nombre completo o por nombre parcial, y permitirá también filtrar por tipo o categoría. Resultado: una lista de archivos coincidentes que muestra el nombre, ubicación y tamaño de cada archivo.

**RF-05. Buscar por categoría:** El sistema mostrará el listado de archivos de la categoría seleccionada por el usuario. Resultado: el usuario ve por separado todos sus archivos de trabajo, los personales, los descargados o de gran tamaño.

**RF-06. Lista de archivos pesados:** El sistema mostrará los archivos que superen cierto tamaño límite (configurable por el usuario) ordenados de mayor a menor tamaño. Resultado: el usuario detecta los archivos que más espacio ocupan.

**RF-07. Comprobación de descargas olvidadas:** El sistema mostrará los archivos de la carpeta de descargas que tengan más de cierta cantidad de días sin ser modificados (configurable). Resultado: una lista de descargas de las que el usuario probablemente ya se había olvidado.

**RF-08. Abrir la ubicación del archivo:** A partir de un resultado de búsqueda, el sistema permitirá abrir la carpeta donde se localiza el archivo. Resultado: el usuario llega directamente al archivo sin tener que buscarlo manualmente.

**RF-09. Actualización del índice:** El sistema permitirá volver a procesar las carpetas, incluyendo archivos nuevos y eliminando los que ya no existan, conservando las categorías cambiadas manualmente o aceptadas desde la IA. Resultado: el índice se mantiene actualizado de acuerdo con el estado actual de las carpetas.

**RF-10. Cambio manual de categoría:** El sistema permitirá al usuario modificar la categoría asignada a un archivo sin cambiar su ubicación original. Resultado: la clasificación se corrige y se conserva para futuras consultas.

**RF-11. Análisis con IA:** El sistema incluirá un modelo de inteligencia artificial que se ejecutará de forma local y analizará los archivos que el usuario seleccione, tomando en cuenta únicamente sus datos básicos (nombre, tipo, tamaño y fecha). A partir de ese análisis, el sistema sugerirá una categoría para cada archivo y el usuario podrá aceptar o rechazar la sugerencia. Resultado: cada archivo analizado recibe una categoría sugerida y, si el usuario la acepta, queda asignada y se conserva al actualizar el índice; si la rechaza, se mantiene la categoría que tenía.

## Requerimientos no funcionales

**RNF-01. Rendimiento de indexación:** El sistema indexará no menos de 10,000 archivos en un tiempo máximo de 2 minutos.

**RNF-02. Rendimiento de búsqueda:** Una búsqueda regresará resultados en menos de 3 segundos con un índice de hasta 50 mil archivos.

**RNF-03. Seguridad y privacidad:** El sistema no modificará, moverá ni eliminará archivos del usuario (solamente los lee y los registra). La indexación, clasificación y búsqueda funcionarán en modo local. Las funciones de IA solo se activarán con permiso del usuario y, cuando usen internet, enviarán únicamente datos básicos del archivo, nunca su contenido.

**RNF-04. Usabilidad:** Alguien que lo utilice por primera vez podrá indexar una carpeta y realizar una búsqueda en menos de 5 minutos sin ayuda externa. Los menús y mensajes serán en español.


### Alcance y limitaciones.

---

El proyecto consiste en desarrollar un programa que permita organizar, clasificar e indexar los archivos personales almacenados en la computadora del usuario. El sistema tendrá una interfaz en español y funcionará de manera local, sin necesidad de conexión a internet.

**Las funciones que estarán incluidas son:**

Selección de carpetas: permitirá al usuario elegir las carpetas que desea analizar.
Indexación de archivos: revisará las carpetas y subcarpetas seleccionadas, registrando el nombre, ubicación, tipo, tamaño y fecha de modificación de cada archivo.
Clasificación automática: organizará los archivos en las categorías de trabajo, personales, descargados y de gran tamaño.
Búsqueda de archivos: permitirá localizar documentos por su nombre completo o parcial, tipo y categoría.
Consulta por categorías: mostrará los archivos separados según su clasificación.
Identificación de archivos pesados: permitirá detectar cuáles son los archivos que ocupan más espacio en la computadora.
Revisión de descargas olvidadas: mostrará los archivos de la carpeta de descargas que llevan cierto tiempo sin modificarse.
Acceso a la ubicación: permitirá abrir directamente la carpeta donde se encuentra el archivo seleccionado.
Actualización del índice: permitirá volver a analizar las carpetas para registrar archivos nuevos y quitar del índice aquellos que ya no existan.
Modificación de categorías: el usuario podrá cambiar manualmente la categoría asignada a un archivo cuando sea necesario.

**Funciones que no se desarrollarán en esta etapa:**
Eliminar o modificar archivos del usuario.
Realizar limpieza automática del almacenamiento.
Funciones que requieran internet, como respaldo o sincronización en la nube.
El programa estará dirigido principalmente a personas que guardan muchos documentos personales, escolares o de trabajo y necesitan una manera más sencilla de encontrarlos y mantenerlos organizados.

**Limitaciones del proyecto**
Aunque el programa busca facilitar la organización de archivos, tendrá algunas limitaciones durante esta primera etapa de desarrollo:

Compatibilidad: el programa estará diseñado únicamente para Windows 10 y Windows 11, por lo que no se garantiza su funcionamiento en otros sistemas operativos como Linux o macOS.
Conexión a internet: no contará con funciones que requieran conexión a internet, ya que trabajará directamente desde la computadora.
Permisos de acceso: no podrá analizar archivos o carpetas que estén protegidos o para los que el usuario no tenga permisos de lectura.
Clasificación: la organización automática dependerá de las reglas establecidas por el sistema, por lo que algunos archivos podrían necesitar una corrección manual.
Seguridad de los archivos: el programa solamente registrará y consultará la información de los archivos. No incluirá funciones para eliminarlos, moverlos o modificar su contenido.
Contenido de los archivos: el sistema no analizará el contenido interno de documentos, fotografías o videos; únicamente utilizará información como el nombre, tipo, ubicación, tamaño y fecha de modificación.
Recursos disponibles: el rendimiento dependerá de la capacidad de almacenamiento y procesamiento de la computadora donde se ejecute el programa.
Tiempo de desarrollo: por tratarse de un proyecto académico, las funciones se limitarán a las establecidas en los requerimientos, sin agregar características adicionales que puedan retrasar su desarrollo.

**Delimitación de la solución**
La solución propuesta llegará hasta el desarrollo de un programa funcional que permita seleccionar carpetas, indexar archivos, clasificarlos, buscarlos y consultar su información. También permitirá identificar archivos pesados y descargas antiguas para que el usuario pueda decidir qué hacer con ellos.
El programa no se encargará de administrar completamente el almacenamiento de la computadora ni de realizar limpieza automática. Su función principal será facilitar la localización y organización de los archivos mediante un índice que el usuario pueda consultar y actualizar cuando lo necesite.


## Organización y priorización de actividades

- **Alta:** Actividades indispensables para que el proyecto pueda avanzar.
- **Media:** Actividades importantes, pero que pueden desarrollarse después de completar las tareas principales.
- **Baja:** Mejoras adicionales que no impiden el funcionamiento principal del sistema.

| Actividad | Prioridad | Semana 1 | Semana 2 | Semana 3 | Semana 4 |
|---|---|:---:|:---:|:---:|:---:|
| 1. Definir datos del índice | Alta | X | | | |
| 2. Selección de carpetas y escaneo (RF-01, RF-02) | Alta | X | | | |
| 3. Clasificación automática con orden de prioridad (RF-03) | Alta | | X | | |
| 4. Diseño de la interfaz en español (RNF-04) | Alta | | X | | |
| 5. Búsqueda por nombre, tipo y categoría (RF-04, RF-05) | Alta | | X | | |
| 6. Integrar el modelo de IA local y las sugerencias de categoría (RF-11) | Alta | | | X | |
| 7. Pruebas de rendimiento, privacidad y usabilidad (RNF-01 a RNF-04) | Media | | | | X |
| 8. Lista de archivos pesados y descargas olvidadas (RF-06, RF-07) | Media | | | X | |
| 9. Abrir ubicación del archivo (RF-08) | Media | | | X | |
| 10. Cambiar categoría manualmente (RF-10) | Media | | | X | |
| 11. Actualizar el índice conservando las categorías cambiadas (RF-09) | Media | | | X | |
| 12. Corregir errores y hacer ajustes finales | Media | | | | X |
| 13. Manual breve de uso y documentación | Baja | | | | X |

## Distribución de responsabilidades

| Integrante | Actividades asignadas | Tareas a realizar |
|------------|-----------------------|-------------------|
| Mariana | Descripción general de la solución y Diseño del sistema | Redactar el panorama general del problema y del funcionamiento de la aplicación para Windows 10 y Windows 11, describir los módulos principales y la experiencia de uso, y estructurar el diseño del sistema para que sea claro y consistente. |
| Robi | Relación entre el diseño y los requerimientos y Organización y priorización de actividades | Vincular cada requerimiento funcional y no funcional con las representaciones de diseño, definir los niveles de prioridad (alta, media, baja) y establecer el calendario de realización de cada actividad. |
| Dafne | Distribución de actividades y Modificaciones del proyecto | Definir y equilibrar las responsabilidades de cada integrante del equipo, documentar los cambios realizados respecto a las actividades 9 y 11, justificar cada modificación y verificar que el documento mantenga coherencia. |

### Tecnologías utilizadas

- **Plataforma:** aplicación de escritorio para Windows 10 y Windows 11.
- **Distribución:** Microsoft Store.
- **Almacenamiento:** índice local con los metadatos básicos de los archivos (nombre, ubicación, tipo, tamaño y fecha de modificación).
- **Arquitectura:** módulos separados de selección y configuración, indexación, clasificación, búsqueda e inteligencia artificial.
- **Inteligencia artificial:** modelo local para funcionar sin internet, con apoyo opcional de un servicio en la nube solo con permiso del usuario y únicamente con metadatos.
- **Interfaz:** menús y mensajes en español.
- **Control de versiones:** Git y GitHub para el trabajo en equipo.
- **Documentación:** Markdown (README.md).

### Conclusión.

En conclusión, este proyecto busca solucionar un problema que muchas personas tienen al utilizar sus computadoras: la desorganización y acumulación de archivos. A través del desarrollo de este programa, se pretende facilitar la búsqueda y clasificación de documentos, fotografías, descargas y otros archivos, evitando que los usuarios pierdan tiempo intentando recordar dónde los guardaron.
Con las funciones de indexación, clasificación automática y búsqueda por categorías, el usuario podrá tener un mejor control de sus archivos y encontrar más fácilmente los que necesita. Aunque el programa tendrá algunas limitaciones, como funcionar únicamente en Windows 10 y Windows 11, consideramos que será una herramienta útil y práctica.
Finalmente, este proyecto nos permitirá aplicar nuestros conocimientos de programación para desarrollar una solución a un problema de la vida cotidiana, creando un programa que facilite la organización y el manejo de archivos personales.


