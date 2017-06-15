/ [Home](Home) / Requisitos
***
# Requisitos del Módulo
Definición del TFG: “Diseño e implementación de un plugin para evaluaciones cruzadas en grupo en la plataforma docente Moodle. Desarrollo de una herramienta que emplea encuestas para gestionar, controlar y evaluar el funcionamiento del trabajo en equipo”.
 
Se detalla a continuación la lista final de requisitos funcionales y no funcionales, resultado de las reuniones iniciales con los profesores tutores de este Trabajo de Fin de Grado.
## Requisitos Funcionales
Se describe la enumeración de requisitos funcionales que implementará el módulo, en base a los siguientes actores identificados:
* Administrador. Mantiene y gestiona la plataforma Moodle.
* Profesor. Administra un curso, lo gestiona y añade actividades. Cada curso podría tener un número indeterminado de profesores. 
* Alumno. Usuario de la plataforma. Cada curso (secuencia de actividades) tiene un número indeterminado de alumnos.
 
1. El plugin permitirá gestionar evaluaciones del trabajo en grupo. Proporcionará a los docentes una herramienta para generar las encuestas de valoración que contestará cada miembro del grupo, permitiéndoles configurar tanto los apartados a valorar que se mostrarán en el cuestionario, como el peso que tendrán los mismos en el cálculo final de la asignación que obtendrá cada miembro del grupo. Proporcionará una encuesta modelo, en forma de criterios ya predefinidos (que se podrá editar desde la vista correspondiente de la instancia). Además permitirá al profesor configurar también el peso que tendrán los criterios en el cálculo final de la asignación que obtendrá cada miembro del grupo. 
1. Se encargará de la gestión de los grupos de alumnos y de hacer llegar los cuestionarios a cada uno de los miembros. Los alumnos contestarán a las encuestas desde la propia plataforma. El plugin manejará los grupos que estén formados en el curso a través de la plataforma, facilitando una interfaz para la selección de los grupos.
1. El módulo realizará el cómputo tras finalizar el proceso de respuesta (encuestas cubiertas), teniendo en cuenta los parámetros prefijados por el profesor, y asignará el resultado al alumno correspondiente.
1. El módulo posibilitará el envió de mensajes y correos electrónicos personalizados a los alumnos participantes.
1. El plugin deberá proporcionar una vista de contenidos por Instancia (view.php). Será la página de inicio de la actividad, que integrará varias vistas en función de los diferentes roles de la plataforma que podrán acceder (administrador, docente, alumno) y de la fase de la actividad (creación, evaluación, resultados). En la fase de resultados se indicará si la autoevaluación es significativamente mayor o menor que la media de sus compañeros.
1. Con el objeto de que los administradores del curso puedan trabajar con el plugin, dispondrán de mecanismos para la creación y la gestión de una nueva instancia del módulo siguiendo las especificaciones de los módulos Actividad de Moodle (formulario mod_form.php).
1. El módulo se comunicará con el core de Moodle e interactuará con la Base de Datos haciendo uso de las APIs que proporciona esta plataforma.
1. Los contenidos de las encuestas podrán incluir: texto, imágenes, galerías de imágenes, y enlaces web.
1. La herramienta incluirá las opciones de previsualización y publicación de los contenidos en el formulario de creación.
1. Cada administrador del curso podrá ver la lista de las instancias del módulo creadas.
1. Las encuestas de valoración tendrán un carácter anónimo, y sólo el profesor tendrá acceso a la información de autoría de las evaluaciones cruzadas.
1. El módulo permitirá a los alumnos participantes guardar evaluaciones incompletas sin necesidad de entregarlas definitivamente. Una vez enviadas, no se podrán modificar.
1. Los profesores sólo podrán editar la encuesta de valoración antes del comienzo del periodo de evaluación, marcado por la fecha de apertura de la actividad (configurable). Tampoco se podrá modificar la encuesta una vez haya sido respondida por algún participante.
1. El módulo ofrecerá la posibilidad de “duplicar” la actividad de evaluación, manteniendo la información de la encuesta de valoración y los grupos participantes en la nueva instancia creada.

## Requisitos No Funcionales
Definición de propiedades y restricciones del sistema.  
1. El plugin será compatible, al menos, con la versión 3 de Moodle (será instalada en FAITIC para el curso que viene).
1. La interfaz de usuario será proporcionada, al menos, en inglés, español y gallego. Diseñada siguiendo el estándar de Moodle para que soporte varios idiomas.
1. Tipo de módulo: Actividad. Las actividades son objetos individuales del curso. Existen actividades de todo tipo, colaborativas, foro, wiki, cuestionarios, etc. Es el tipo de módulo más desarrollado, se instalan en el directorio mod dentro de la raíz de Moodle.
1. Seguirá la estructura de directo1ios y ficheros de los módulos en Moodle.
1. El código de los ficheros será estructurado siguiendo el modelo estándar que se marca desde la plataforma.