Fuente de Datos Sociométricos

Una herramienta web moderna, intuitiva y completa para la recolección, análisis y exportación de datos sociométricos en el aula. Diseñada para facilitar la labor docente y orientadora, permitiendo evaluar el clima social y las relaciones interpersonales de los grupos de alumnos.

📋 Descripción

Esta aplicación es una Single Page Application (SPA) contenida en un único archivo HTML. No requiere instalación de servidores ni bases de datos complejas. Funciona directamente en cualquier navegador web moderno.

Permite realizar un Test Sociométrico completo que incluye:

Evaluación de Pares: Elecciones positivas y negativas entre compañeros.

Autopercepción (Meta-percepción): Qué cree el alumno que piensan los demás sobre él/ella.

Análisis Cualitativo: Recogida de motivos para cada elección.

✨ Características Principales

🎨 Interfaz Moderna y Amigable: Diseño "Pastel UI" con Tailwind CSS, pensado para ser agradable visualmente y fácil de usar.

⚙️ Configuración Flexible:

Carga de listas de alumnos mediante Excel (.xlsx), PDF o texto.

Gestión manual de listas.

Modo Prueba Rápida: Genera datos simulados automáticamente para probar la herramienta al instante.

📝 Recogida de Datos Intuitiva:

Interfaz paso a paso para cada alumno.

Sistema de caritas (smileys) para facilitar la respuesta emocional.

Campos para justificar las respuestas (motivos).

📊 Análisis en Tiempo Real:

Matriz Sociométrica Real: Visualización de los votos emitidos.

Matriz de Autopercepción: Visualización de las creencias de los alumnos.

Resumen Global: Tabla comparativa de popularidad real vs. percibida y listado de motivos.

ntos Exportación Profesional:

Informes PDF: Generación de documentos listos para imprimir (General, Autopercepción y Contraste) con portadas y tablas formateadas.

Excel/CSV: Descarga de los datos brutos para análisis estadístico externo (SPSS, Excel, etc.).

🛡️ Privacidad: Todos los datos se procesan localmente en el navegador del usuario. No se envía información a ningún servidor externo.

🚀 Cómo Usar

¡Es muy sencillo! Al ser un archivo único, tienes dos opciones:

Opción A: Uso Directo

Descarga el archivo FuenteDatosSociometricos.html.

Haz doble clic sobre él para abrirlo en tu navegador web favorito (Chrome, Edge, Firefox, Safari).

¡Listo para usar!

Opción B: Alojamiento Web

Puedes subir el archivo html a cualquier servicio de hosting estático como GitHub Pages, Netlify o Vercel para tenerlo accesible online.

🛠️ Tecnologías Utilizadas

React 18: Para la lógica de la interfaz de usuario.

Tailwind CSS: Para el diseño y estilos (vía CDN).

SheetJS (xlsx): Para la lectura y manejo de archivos Excel.

jsPDF & autoTable: Para la generación de informes PDF profesionales.

Babel: Para la transpilación de JSX en el navegador.

Lucide Icons: Iconografía vectorial.

📖 Guía Rápida de la App

Pestaña CONFIGURACIÓN:

Selecciona el grupo.

Sube el listado de alumnos o usa el botón "Prueba Rápida" para ver una demo.

Pestaña DATOS:

Selecciona el nombre del alumno que va a responder.

El alumno marca sus afinidades (+/-) y motivos.

El alumno marca qué cree que piensan los demás de él/ella.

Guardar y pasar al siguiente.

Pestaña ANÁLISIS:

Revisa las matrices y tablas resumen para detectar líderes, rechazados o alumnos aislados.

Pestaña EXPORTACIÓN:

Descarga los informes necesarios o reinicia la aplicación para un nuevo grupo.

👤 Autor

Desarrollado con ❤️ por El loco de la mochila.

Esta herramienta es de código abierto y uso libre para fines educativos.
