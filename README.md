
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

### Conclusión.

En conclusión, este proyecto busca solucionar un problema que muchas personas tienen al utilizar sus computadoras: la desorganización y acumulación de archivos. A través del desarrollo de este programa, se pretende facilitar la búsqueda y clasificación de documentos, fotografías, descargas y otros archivos, evitando que los usuarios pierdan tiempo intentando recordar dónde los guardaron.
Con las funciones de indexación, clasificación automática y búsqueda por categorías, el usuario podrá tener un mejor control de sus archivos y encontrar más fácilmente los que necesita. Aunque el programa tendrá algunas limitaciones, como funcionar únicamente en Windows 10 y Windows 11, consideramos que será una herramienta útil y práctica.
Finalmente, este proyecto nos permitirá aplicar nuestros conocimientos de programación para desarrollar una solución a un problema de la vida cotidiana, creando un programa que facilite la organización y el manejo de archivos personales.
